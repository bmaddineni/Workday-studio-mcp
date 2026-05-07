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

### [2026-05-03] cc:http-out requires endpoint= attribute, not cc:url child element
**Category**: Schema
**Trigger**: Validator returned MISSING_ATTR_ENDPOINT when assembly used child element cc:url for the URL. Tool-generated step used cc:url but validator required endpoint= attribute.
**Pattern**: cc:http-out takes the target URL as an endpoint= attribute (MVEL expression), not a child cc:url element. Use routes-response-to (not routes-to) for the downstream step. The method goes in a child cc:method element.
**Example**:
```xml
<![CDATA[<!-- WRONG -->
<cc:http-out id="FetchToken" routes-to="Next">
    <cc:url>props['Token URL']</cc:url>
</cc:http-out>

<!-- CORRECT -->
<cc:http-out id="FetchToken" endpoint="props['Token URL']" routes-response-to="Next">
    <cc:method>POST</cc:method>
</cc:http-out>]]>
```
**Promote to**: all
**Status**: raw

### [2026-05-03] OAuth2 client-credentials flow pattern for cc:http-out
**Category**: HTTP
**Trigger**: Building Workday-to-ServiceNow integration requiring OAuth2 token fetch before per-record POSTs.
**Pattern**: Use a cc:async-mediation (cc:write + cc:set-headers) to build the request body and Content-Type header BEFORE the cc:http-out, since cc:http-out has no body/header child elements. Then cc:async-mediation with cc:json-to-xml + cc:eval to extract access_token into props['oauth_token']. Authorization header for subsequent calls set via cc:set-headers in the pre-POST async-mediation using: value="'Bearer ' + props['oauth_token']"
**Example**:
```xml
<![CDATA[<cc:async-mediation id="DoSetTokenRequest" routes-to="FetchToken">
    <cc:steps>
        <cc:write id="BuildTokenBody">
            <cc:message>
                <cc:text>grant_type=client_credentials&amp;client_id=@{props['Client ID']}&amp;client_secret=@{props['Client Secret']}</cc:text>
            </cc:message>
        </cc:write>
        <cc:set-headers id="SetTokenContentType">
            <cc:header name="Content-Type" value="application/x-www-form-urlencoded"/>
        </cc:set-headers>
    </cc:steps>
    <cc:send-error id="SetTokenRequestError" rethrow-error="false" routes-to="DeliverError"/>
</cc:async-mediation>
<cc:http-out id="FetchToken" endpoint="props['Token URL']" routes-response-to="DoExtractToken">
    <cc:method>POST</cc:method>
</cc:http-out>
<cc:async-mediation id="DoExtractToken" routes-to="NextStep">
    <cc:steps>
        <cc:json-to-xml id="ParseTokenJson"/>
        <cc:eval id="StoreOAuthToken">
            <cc:expression>props['oauth_token'] = xpath('/map/access_token')</cc:expression>
        </cc:eval>
    </cc:steps>
    <cc:send-error id="ExtractTokenError" rethrow-error="false" routes-to="DeliverError"/>
</cc:async-mediation>]]>
```
**Promote to**: patterns.md
**Status**: raw

### [2026-05-03] cc:set-headers requires cc:add-headers wrapper around cc:header children
**Category**: Schema
**Trigger**: Studio schema error: "Invalid content was found starting with element cc:header. One of cc:remove-headers, cc:add-headers is expected." when cc:header was a direct child of cc:set-headers.
**Pattern**: cc:header elements must be wrapped in cc:add-headers (or cc:remove-headers to remove) inside cc:set-headers. Direct cc:header children of cc:set-headers are a schema violation.
**Example**:
```xml
<![CDATA[<!-- WRONG -->
<cc:set-headers id="SetHeaders">
    <cc:header name="Content-Type" value="application/json"/>
</cc:set-headers>

<!-- CORRECT -->
<cc:set-headers id="SetHeaders">
    <cc:add-headers>
        <cc:header name="Content-Type" value="application/json"/>
        <cc:header name="Authorization" value="'Bearer ' + props['oauth_token']"/>
    </cc:add-headers>
</cc:set-headers>]]>
```
**Promote to**: all
**Status**: raw

### [2026-05-03] Four cc:http-out and cc:set-headers schema rules confirmed from Studio errors
**Category**: Schema
**Trigger**: Multiple Studio cvc-complex-type errors when opening assembly: cc:method invalid child, cc:header invalid child of cc:add-headers, cc:xpath-splitter must have no children, cloud:attribute-map-service invalid inside cc:integration-system.
**Pattern**: 1. cc:http-out method is an attribute (method="POST"), NOT a cc:method child element. Valid children are only cc:binding, cc:http-auth, cc:https-properties. 2. cc:add-header (singular) is the correct child of cc:add-headers, not cc:header. 3. cc:xpath-splitter is a self-closing element — namespace prefixes used in its xpath= attribute must be declared on the root beans element, not via a cc:namespaces child. 4. cloud:attribute-map-service is NOT valid inside cc:integration-system in the assembly XML. ISAs are configured via the Workday tenant UI post-deploy; only cloud:retrieval-service (and similar service elements) belong in the assembly.
**Example**:
```xml
<![CDATA[<!-- cc:http-out: method as attribute, self-closing -->
<cc:http-out id="FetchToken" endpoint="props['Token URL']" method="POST" routes-response-to="DoExtractToken"/>

<!-- cc:set-headers: cc:add-header singular -->
<cc:set-headers id="SetHeaders">
    <cc:add-headers>
        <cc:add-header name="Authorization" value="'Bearer ' + props['oauth_token']"/>
    </cc:add-headers>
</cc:set-headers>

<!-- cc:xpath-splitter: self-closing, namespace on beans root -->
<beans ... xmlns:ws="urn:com.workday/workersync" ...>
    ...
    <cc:xpath-splitter xpath="//ws:Worker[ws:Status/ws:Staffing_Event='HIR']"/>

<!-- cc:integration-system: no attribute-map-service -->
<cc:integration-system name="INT100_...">
    <cloud:retrieval-service name="INT100_..._Retrieval"/>
</cc:integration-system>]]>
```
**Promote to**: all
**Status**: raw

### [2026-05-03] cc:http-out HTTP method goes inside cc:binding child element
**Category**: Schema
**Trigger**: Studio error: Attribute 'method' is not allowed to appear in element 'cc:http-out' — after trying both cc:method child and method= attribute, confirmed that method must be a cc:binding child.
**Pattern**: cc:http-out POST/PUT/DELETE: use a cc:binding child with method= attribute. GET is likely the default (no cc:binding needed). Neither a method= attribute on cc:http-out itself nor a cc:method child element is valid.
**Example**:
```xml
<![CDATA[<cc:http-out id="PostWorkerRecord" endpoint="props['ServiceNow API URL']">
    <cc:binding method="POST"/>
</cc:http-out>]]>
```
**Promote to**: all
**Status**: raw

### [2026-05-03] cc:http-out confirmed correct syntax: http-method attribute, @{} endpoint template
**Category**: Schema
**Trigger**: Iterated through cc:method child, method= attribute, cc:binding method= attribute — all invalid. Confirmed correct form from hashmap_INT_Studio_StarterKit at line 1590 and 4886.
**Pattern**: cc:http-out uses http-method="POST|GET|DELETE|PUT" as an attribute (not method=, not cc:binding, not cc:method child). Endpoint uses @{expression} template syntax. Add store-message="none". No cc:binding needed for simple calls.
**Example**:
```xml
<![CDATA[<cc:http-out id="PostWorkerRecord"
    store-message="none"
    endpoint="@{props['ServiceNow API URL']}"
    http-method="POST"
    routes-response-to="NextStep"/>]]>
```
**Promote to**: all
**Status**: raw
