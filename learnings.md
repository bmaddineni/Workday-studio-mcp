# Studio Learnings

Append-only intake log. When Claude Code discovers a new Studio pattern, schema rule, or gotcha during a build session, it appends an entry here.

Entries get promoted to `docs/studio-integration-patterns.md`, `src/tools/get-step-type-reference.mjs`, or `src/tools/validate-assembly.mjs` during periodic review.

---

## Entry format

```
### [YYYY-MM-DD] Short title
**Category**: Schema | Diagram | MVEL | XSLT | Assembly | HTTP | Error | Other
**Trigger**: What caused the discovery (e.g. "build failed with scala.MatchError on splitter step")
**Pattern**: What we learned — specific and actionable
**Example** (optional):
​```xml
<!-- minimal reproduction or correct form -->
​```
**Promote to**: patterns.md | get-step-type-reference.mjs | validate-assembly.mjs | all
**Status**: raw
```

---

<!-- newest entries first -->

### [2026-05-03] cc:http-out correct syntax: http-method attribute, @{} endpoint, routes-response-to
**Category**: Schema
**Trigger**: Iterated through cc:url child, cc:method child, method= attribute, and cc:binding method= attribute — all invalid. Confirmed correct form from hashmap_INT_Studio_StarterKit lines 1590 and 4886.
**Pattern**: cc:http-out takes the URL as endpoint="@{expr}" (template syntax, not bare MVEL), the verb as http-method="POST|GET|PUT|DELETE" (attribute, not a child element), uses routes-response-to for the downstream step (not routes-to), and store-message="none". No children are needed for simple calls. cc:binding, cc:http-auth, and cc:https-properties are the only valid children and are only required for auth/TLS config.
**Example**:
```xml
<!-- WRONG — every form that fails -->
<cc:http-out id="Post" endpoint="props['URL']" routes-to="Next">
    <cc:url>props['URL']</cc:url>   <!-- invalid child -->
    <cc:method>POST</cc:method>     <!-- invalid child -->
</cc:http-out>
<cc:http-out id="Post" endpoint="props['URL']" method="POST"/>   <!-- method= not allowed -->
<cc:http-out id="Post" endpoint="props['URL']">
    <cc:binding method="POST"/>     <!-- method= not allowed on cc:binding -->
</cc:http-out>

<!-- CORRECT -->
<cc:http-out id="PostWorkerRecord"
    store-message="none"
    endpoint="@{props['ServiceNow API URL']}"
    http-method="POST"
    routes-response-to="NextStep"/>
```
**Promote to**: all
**Status**: raw

### [2026-05-03] OAuth2 client-credentials flow: full assembly pattern
**Category**: HTTP
**Trigger**: Building Workday-to-ServiceNow integration requiring OAuth2 token fetch before per-record POSTs.
**Pattern**: cc:http-out has no body or header child elements. Build the request body with cc:write and set Content-Type with cc:set-headers (in a preceding cc:async-mediation) before the cc:http-out. Parse the JSON response with cc:json-to-xml then cc:eval to store the token. Use cc:set-headers with cc:add-headers > cc:add-header before each POST to set the Authorization header.
**Example**:
```xml
<cc:async-mediation id="DoSetTokenRequest" handle-downstream-errors="true" routes-to="FetchToken">
    <cc:steps>
        <cc:write id="BuildTokenBody">
            <cc:message>
                <cc:text>grant_type=client_credentials&amp;client_id=@{props['Client ID']}&amp;client_secret=@{props['Client Secret']}</cc:text>
            </cc:message>
        </cc:write>
        <cc:set-headers id="SetContentType">
            <cc:add-headers>
                <cc:add-header name="Content-Type" value="application/x-www-form-urlencoded"/>
            </cc:add-headers>
        </cc:set-headers>
    </cc:steps>
    <cc:send-error id="SetTokenRequestError" rethrow-error="false" routes-to="DeliverError"/>
</cc:async-mediation>
<cc:http-out id="FetchToken" store-message="none" endpoint="@{props['Token URL']}" http-method="POST" routes-response-to="DoExtractToken"/>
<cc:async-mediation id="DoExtractToken" handle-downstream-errors="true" routes-to="NextStep">
    <cc:steps>
        <cc:json-to-xml id="ParseTokenJson"/>
        <cc:eval id="StoreOAuthToken">
            <cc:expression>props['oauth_token'] = xpath('/map/access_token')</cc:expression>
        </cc:eval>
    </cc:steps>
    <cc:send-error id="ExtractTokenError" rethrow-error="false" routes-to="DeliverError"/>
</cc:async-mediation>
<!-- Per-record: set Bearer header before the POST http-out -->
<cc:async-mediation id="DoTransformWorker" handle-downstream-errors="true" routes-to="PostWorkerRecord">
    <cc:steps>
        <cc:xslt-plus id="Transform" url="MyTransform.xsl"/>
        <cc:set-headers id="SetBearerHeader">
            <cc:add-headers>
                <cc:add-header name="Content-Type" value="application/json"/>
                <cc:add-header name="Authorization" value="'Bearer ' + props['oauth_token']"/>
            </cc:add-headers>
        </cc:set-headers>
    </cc:steps>
    <cc:send-error id="TransformError" rethrow-error="false" routes-to="DeliverError"/>
</cc:async-mediation>
<cc:http-out id="PostWorkerRecord" store-message="none" endpoint="@{props['ServiceNow API URL']}" http-method="POST"/>
```
**Promote to**: patterns.md
**Status**: raw

### [2026-05-03] cc:set-headers: child must be cc:add-header (singular) inside cc:add-headers
**Category**: Schema
**Trigger**: Studio schema errors: "cc:header not valid — expected cc:remove-headers or cc:add-headers" then "cc:header not valid — expected cc:add-header".
**Pattern**: Two-level structure: cc:set-headers > cc:add-headers > cc:add-header (singular). cc:header is not valid anywhere in this chain. To remove headers use cc:set-headers > cc:remove-headers > cc:remove-header.
**Example**:
```xml
<!-- WRONG -->
<cc:set-headers id="SetHeaders">
    <cc:header name="Authorization" value="'Bearer ' + props['oauth_token']"/>
</cc:set-headers>

<!-- ALSO WRONG — cc:header not cc:add-header -->
<cc:set-headers id="SetHeaders">
    <cc:add-headers>
        <cc:header name="Authorization" value="'Bearer ' + props['oauth_token']"/>
    </cc:add-headers>
</cc:set-headers>

<!-- CORRECT -->
<cc:set-headers id="SetHeaders">
    <cc:add-headers>
        <cc:add-header name="Authorization" value="'Bearer ' + props['oauth_token']"/>
    </cc:add-headers>
</cc:set-headers>
```
**Promote to**: all
**Status**: raw

### [2026-05-03] cc:xpath-splitter is self-closing; namespace prefixes go on beans root
**Category**: Schema
**Trigger**: Studio error "cc:xpath-splitter must have no character or element information item children" when cc:namespaces child was present. Studio auto-formatter kept restoring the cc:namespaces child when xmlns:ws was absent from the beans root.
**Pattern**: cc:xpath-splitter is a schema-empty element (self-closing only). Any namespace prefix used in its xpath= attribute must be declared on the root <beans> element. Do not add a cc:namespaces child — it is invalid and will also be re-added by Studio's formatter if the prefix is not already on <beans>.
**Example**:
```xml
<!-- On the beans root -->
<beans ...
    xmlns:ws="urn:com.workday/workersync"
    ...>

<!-- Splitter: self-closing, uses ws: prefix from beans root -->
<cc:splitter id="SplitNewHires">
    <cc:sub-route name="ProcessWorker" routes-to="DoTransformWorker"/>
    <cc:xpath-splitter xpath="//ws:Worker[ws:Status/ws:Staffing_Event='HIR' and ws:Status/ws:Hire_Rescinded='false' and ws:Status/ws:Active='true']"/>
</cc:splitter>
```
**Promote to**: all
**Status**: raw

### [2026-05-03] cloud:attribute-map-service must come before cloud:retrieval-service
**Category**: Schema
**Trigger**: Studio schema error "invalid content found starting with cloud:attribute-map-service, expected retrieval-service..." when attribute-map-service appeared after retrieval-service. Studio's auto-formatter placed attribute-map-service first and error disappeared.
**Pattern**: Inside cc:integration-system, cloud:attribute-map-service must precede cloud:retrieval-service. Both are valid in the assembly XML (attribute-map-service defines the ISA schema; retrieval-service registers the connector). Order: attribute-map-service → retrieval-service.
**Example**:
```xml
<!-- WRONG order -->
<cc:integration-system name="INT100_...">
    <cloud:retrieval-service name="INT100_..._Retrieval"/>
    <cloud:attribute-map-service name="INT100_..._Attributes">...</cloud:attribute-map-service>
</cc:integration-system>

<!-- CORRECT order -->
<cc:integration-system name="INT100_...">
    <cloud:attribute-map-service name="INT100_..._Attributes">
        <cloud:attribute name="Token URL">
            <cloud:type><cloud:simple-type>text</cloud:simple-type></cloud:type>
            <cloud:display-option>required-for-launch</cloud:display-option>
        </cloud:attribute>
    </cloud:attribute-map-service>
    <cloud:retrieval-service name="INT100_..._Retrieval"/>
</cc:integration-system>
```
**Promote to**: all
**Status**: raw
