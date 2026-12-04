D:\piaic-mcp\learn-mcp\step-04-auth>findstr /s /n /i "requireMcpAuth" node_modules\@better-auth\mcp\dist\*.d.mts
node_modules\@better-auth\mcp\dist\index.d.mts:42:     * Unlike `requireMcpAuth`, this handler has no auth instance to store
node_modules\@better-auth\mcp\dist\index.d.mts:135:interface RequireMcpAuthOptions {
node_modules\@better-auth\mcp\dist\index.d.mts:196:export declare const requireMcpAuth: <Auth extends {
node_modules\@better-auth\mcp\dist\index.d.mts:199:}>(auth: Auth, handler: (request: Request, accessTokenClaims: JWTPayload) => Awaitable<Response>, opts?: RequireMcpAuthOptions) => (req: Request) => Promise<Response>;
node_modules\@better-auth\mcp\dist\index.d.mts:200:export type { McpOptions, McpProtectedRequestHandlerOptions, RequireMcpAuthOptions };
D:\piaic-mcp\learn-mcp\step-04-auth>findstr /s /n /i "createMcpHandler" node_modules\@modelcontextprotocol\server\dist\*.d.mts
node_modules\@modelcontextprotocol\server\dist\createMcpHandler-DzlXH0KL.d.mts:131: * The serving entry (`createMcpHandler`) owns the per-stream listen router:
node_modules\@modelcontextprotocol\server\dist\createMcpHandler-DzlXH0KL.d.mts:176: * Typed publish-side facade over `bus.publish` returned by `createMcpHandler`:
node_modules\@modelcontextprotocol\server\dist\createMcpHandler-DzlXH0KL.d.mts:191://#region src/server/createMcpHandler.d.ts
node_modules\@modelcontextprotocol\server\dist\createMcpHandler-DzlXH0KL.d.mts:196: * a fresh instance: {@linkcode createMcpHandler} once per HTTP request, and
node_modules\@modelcontextprotocol\server\dist\createMcpHandler-DzlXH0KL.d.mts:210:   * traffic. Under {@linkcode createMcpHandler} a `legacy` instance serves
node_modules\@modelcontextprotocol\server\dist\createMcpHandler-DzlXH0KL.d.mts:228: * {@linkcode createMcpHandler}, or one connection (or one discarded
node_modules\@modelcontextprotocol\server\dist\createMcpHandler-DzlXH0KL.d.mts:253:/** Options for {@linkcode createMcpHandler}. */
node_modules\@modelcontextprotocol\server\dist\createMcpHandler-DzlXH0KL.d.mts:254:interface CreateMcpHandlerOptions {
node_modules\@modelcontextprotocol\server\dist\createMcpHandler-DzlXH0KL.d.mts:327: * The handler returned by {@linkcode createMcpHandler}: a web-standard
node_modules\@modelcontextprotocol\server\dist\createMcpHandler-DzlXH0KL.d.mts:382: * Whether {@linkcode createMcpHandler} would route this request to its legacy
node_modules\@modelcontextprotocol\server\dist\createMcpHandler-DzlXH0KL.d.mts:401: * runs exactly the code `createMcpHandler` runs to make the routing decision,
node_modules\@modelcontextprotocol\server\dist\createMcpHandler-DzlXH0KL.d.mts:413: * import { createMcpHandler, isLegacyRequest } from '@modelcontextprotocol/server';
node_modules\@modelcontextprotocol\server\dist\createMcpHandler-DzlXH0KL.d.mts:415: * const modern = createMcpHandler(factory, { legacy: 'reject' });
node_modules\@modelcontextprotocol\server\dist\createMcpHandler-DzlXH0KL.d.mts:495:declare function createMcpHandler(factory: McpServerFactory, options?: CreateMcpHandlerOptions): McpHttpHandler;
node_modules\@modelcontextprotocol\server\dist\createMcpHandler-DzlXH0KL.d.mts:497:export { PerRequestHTTPServerTransportOptions as _, McpHandlerRequestOptions as a, McpServerFactory as c, legacyStatelessFallback as d, InMemoryServerEventBus as f, PerRequestHTTPServerTransport as g, ServerNotifier as h, LegacyStatelessFallbackOptions as i, createMcpHandler as l, ServerEventBus as m, IsLegacyRequestOptions as n, McpHttpHandler as o, ServerEvent as p, LegacyHttpHandler as r, McpRequestContext as s, CreateMcpHandlerOptions as t, isLegacyRequest as u, PerRequestMessageExtra as v, PerRequestResponseMode as y };
node_modules\@modelcontextprotocol\server\dist\createMcpHandler-DzlXH0KL.d.mts:498://# sourceMappingURL=createMcpHandler-DzlXH0KL.d.mts.mapnode_modules\@modelcontextprotocol\server\dist\extension-B1GvIBnG.d.mts:82:   * `true`, tell clients (`resources/list_changed`); behind `createMcpHandler`, call `handler.notify.resourcesChanged()`.
node_modules\@modelcontextprotocol\server\dist\extension-B1GvIBnG.d.mts:133:   * stateful 2025-11-25 HTTP sessions). Servers that `createMcpHandler` builds per
node_modules\@modelcontextprotocol\server\dist\index.d.mts:3:import { _ as PerRequestHTTPServerTransportOptions, a as McpHandlerRequestOptions, c as McpServerFactory, d as legacyStatelessFallback, f as InMemoryServerEventBus, g as PerRequestHTTPServerTransport, h as ServerNotifier, i as LegacyStatelessFallbackOptions, l as createMcpHandler, m as ServerEventBus, n as IsLegacyRequestOptions, o as McpHttpHandler, p as ServerEvent, r as LegacyHttpHandler, s as McpRequestContext, t as CreateMcpHandlerOptions, u as isLegacyRequest, v as PerRequestMessageExtra, y as PerRequestResponseMode } from "./createMcpHandler-DzlXH0KL.mjs";
node_modules\@modelcontextprotocol\server\dist\index.d.mts:810:export { Annotations, type AnyToolHandler, AudioContent, AuthInfo, type AuthMetadataOptions, type AuthorizationServerMetadata, BAGGAGE_META_KEY, type BaseContext, BaseMetadata, type BaseToolCallback, type BearerAuthOptions, BlobResourceContents, BooleanSchema, CLIENT_CAPABILITIES_META_KEY, CLIENT_INFO_META_KEY, type CacheHint, type CacheScope, CallToolRequest, CallToolRequestParams, CallToolResult, CancelTaskRequest, CancelTaskResult, CancelledNotification, CancelledNotificationParams, ClientCapabilities, type ClientContext, ClientNotification, ClientRequest, ClientResult, CompatibilityCallToolResult, type CompletableSchema, type CompleteCallback, CompleteRequest, CompleteRequestParams, CompleteRequestPrompt, CompleteRequestResourceTemplate, type CompleteResourceTemplateCallback, CompleteResult, ContentBlock, type CreateMcpHandlerOptions, CreateMessageRequest, CreateMessageRequestParams, CreateMessageRequestParamsBase, CreateMessageRequestParamsWithTools, CreateMessageResult, CreateMessageResultWithTools, CreateTaskResult, Cursor, DEFAULT_MAX_REQUEST_BODY_SIZE, DEFAULT_NEGOTIATED_PROTOCOL_VERSION, DEFAULT_REQUEST_TIMEOUT_MSEC, DiscoverRequest, DiscoverResult, type ElicitInputParams, ElicitRequest, ElicitRequestFormParams, ElicitRequestParams, ElicitRequestURLParams, ElicitResult, ElicitationCompleteNotification, ElicitationCompleteNotificationParams, EmbeddedResource, EmptyResult, EnumSchema, type EventId, type EventStore, type FetchLike, GetPromptRequest, GetPromptRequestParams, GetPromptResult, GetTaskPayloadRequest, GetTaskPayloadResult, GetTaskRequest, GetTaskResult, type HandleRequestOptions, HandlerResultTypeMap, type HostHeaderValidationResult, INTERNAL_ERROR, INVALID_PARAMS, INVALID_REQUEST, Icon, Icons, type IdJagTokenExchangeResponse, ImageContent, Implementation, InMemoryServerEventBus, InMemoryTransport, type InboundClassificationOutcome, type InboundHttpRequest, type InboundLadderRejection, type InboundLegacyRoute, type InboundLegacyRouteReason, type InboundModernRoute, type InboundValidationRung, InitializeRequest, InitializeRequestParams, InitializeResult, InitializedNotification, InputRequest, InputRequests, InputRequiredResult, type InputRequiredSpec, InputResponse, type InputResponseView, InputResponses, InternalError, InvalidParamsError, InvalidRequestError, type IsLegacyRequestOptions, JSONArray, JSONObject, JSONRPCErrorResponse, JSONRPCMessage, JSONRPCNotification, JSONRPCRequest, JSONRPCResponse, JSONRPCResultResponse, JSONRPC_VERSION, JSONValue, type JsonSchemaType, type JsonSchemaValidator, type JsonSchemaValidatorResult, LATEST_PROTOCOL_VERSION, LOG_LEVEL_META_KEY, type LegacyHttpHandler, type LegacyStatelessFallbackOptions, LegacyTitledEnumSchema, ListChangedCallback, ListChangedHandlers, ListChangedOptions, ListPromptsRequest, ListPromptsResult, ListResourceTemplatesRequest, ListResourceTemplatesResult, type ListResourcesCallback, ListResourcesRequest, ListResourcesResult, ListRootsRequest, ListRootsResult, ListTasksRequest, ListTasksResult, ListToolsRequest, ListToolsResult, LoggingLevel, LoggingMessageNotification, LoggingMessageNotificationParams, METHOD_NOT_FOUND, type McpHandlerRequestOptions, type McpHttpHandler, type McpRequestContext, McpServer, type McpServerFactory, type McpServerOptions, MessageClassification, MessageExtraInfo, MetaObject, MethodNotFoundError, MissingRequiredClientCapabilityError, MissingRequiredClientCapabilityErrorData, ModelHint, ModelPreferences, MultiSelectEnumSchema, Notification, NotificationMethod, type NotificationOptions, NotificationParams, NotificationTypeMap, NumberSchema, type OAuthClientInformation, type OAuthClientInformationFull, type OAuthClientInformationMixed, type OAuthClientMetadata, type OAuthClientRegistrationError, OAuthError, OAuthErrorCode, type OAuthErrorResponse, type OAuthMetadata, type OAuthProtectedResourceMetadata, type OAuthTokenRevocationRequest, type OAuthTokenVerifier, type OAuthTokens, type OpenIdProviderDiscoveryMetadata, type OpenIdProviderMetadata, type OriginValidationResult, PARSE_ERROR, PROTOCOL_VERSION_META_KEY, PaginatedRequest, PaginatedRequestParams, PaginatedResult, ParseError, PerRequestHTTPServerTransport, type PerRequestHTTPServerTransportOptions, type PerRequestMessageExtra, type PerRequestResponseMode, PingRequest, PrimitiveSchemaDefinition, Progress, type ProgressCallback, ProgressNotification, ProgressNotificationParams, ProgressToken, Prompt, PromptArgument, type PromptCallback, PromptListChangedNotification, PromptMessage, PromptReference, Protocol, type ProtocolEra, ProtocolError, ProtocolErrorCode, type ProtocolOptions, RELATED_TASK_META_KEY, ReadBuffer, type ReadResourceCallback, ReadResourceRequest, ReadResourceRequestParams, ReadResourceResult, type ReadResourceTemplateCallback, type RegisteredPrompt, type RegisteredResource, type RegisteredResourceTemplate, type RegisteredTool, RelatedTaskMetadata, Request$1 as Request, type RequestHandlerSchemas, RequestId, RequestMeta, RequestMetaEnvelope, RequestMetaObject, RequestMethod, type RequestOptions, RequestParams, type RequestStateAccessor, type RequestStateCodec, type RequestStateCodecOptions, RequestTypeMap, Resource, ResourceContents, ResourceLink, ResourceListChangedNotification, type ResourceMetadata, ResourceNotFoundError, ResourceRequestParams, ResourceTemplate, ResourceTemplateReference, ResourceTemplateType, ResourceUpdatedNotification, ResourceUpdatedNotificationParams, Result, ResultMetaObject, ResultTypeMap, Role, Root, RootsListChangedNotification, SERVER_INFO_META_KEY, STDIO_DEFAULT_MAX_BUFFER_SIZE, SUBSCRIPTION_ID_META_KEY, SUPPORTED_PROTOCOL_VERSIONS, SamplingContent, SamplingMessage, SamplingMessageContentBlock, type ScopeChallenge, type ScopeChallengeHandler, SdkError, SdkErrorCode, SdkHttpError, type SdkHttpErrorData, Server, ServerCapabilities, type ServerContext, type ServerEvent, type ServerEventBus, ServerNotification, type ServerNotifier, type ServerOptions, ServerRequest, ServerResult, SetLevelRequest, SetLevelRequestParams, SingleSelectEnumSchema, type SpecTypeName, type SpecTypes, type StandardSchemaV1, type StandardSchemaV1Sync, type StandardSchemaWithJSON, type StoredOAuthClientInformation, type StoredOAuthTokens, type StreamId, StringSchema, SubscribeRequest, SubscribeRequestParams, SubscriptionFilter, SubscriptionsAcknowledgedNotification, SubscriptionsAcknowledgedNotificationParams, SubscriptionsListenRequest, SubscriptionsListenRequestParams, SubscriptionsListenResult, SubscriptionsListenResultMeta, TRACEPARENT_META_KEY, TRACESTATE_META_KEY, Task, TaskAugmentedRequestParams, TaskCreationParams, TaskMetadata, TaskStatus, TaskStatusNotification, TaskStatusNotificationParams, TextContent, TextResourceContents, TitledMultiSelectEnumSchema, TitledSingleSelectEnumSchema, Tool, ToolAnnotations, type ToolCallback, ToolChoice, ToolExecution, ToolListChangedNotification, ToolResultContent, ToolUseContent, type Transport, type TransportSendOptions, UnsubscribeRequest, UnsubscribeRequestParams, UnsupportedProtocolVersionError, UnsupportedProtocolVersionErrorData, UntitledMultiSelectEnumSchema, UntitledSingleSelectEnumSchema, UriTemplate, UrlElicitationRequiredError, type Variables, type VerifyBearerTokenOptions, WebStandardStreamableHTTPServerTransport, type WebStandardStreamableHTTPServerTransportOptions, acceptedContent, assertCompleteRequestPrompt, assertCompleteRequestResourceTemplate, bearerAuthChallengeResponse, buildOAuthProtectedResourceMetadata, checkResourceAllowed, classifyInboundRequest, completable, createFetchWithInit, createMcpHandler, createRequestStateCodec, deserializeMessage, fromJsonSchema, getDisplayName, getOAuthProtectedResourceMetadataUrl, hostHeaderValidationResponse, inputRequired, inputResponse, isCallToolResult, isCompletable, isInitializeRequest, isInitializedNotification, isInputRequiredResult, isJSONRPCErrorResponse, isJSONRPCNotification, isJSONRPCRequest, isJSONRPCResponse, isJSONRPCResultResponse, isJsonContentType, isLegacyRequest, isSpecType, isTaskAugmentedRequestParams, type jsonSchemaValidator, legacyStatelessFallback, localhostAllowedHostnames, localhostAllowedOrigins, mergeCapabilities, oauthMetadataResponse, originValidationResponse, parseJSONRPCMessage, preloadSchemas, readRequestBody, requireBearerAuth, requireScopes, resourceUrlFromServerUrl, serializeMessage, specTypeSchemas, validateHostHeader, validateOriginHeader, verifyBearerToken };
node_modules\@modelcontextprotocol\server\dist\mcp-BCJHyo7l.d.mts:2999:   * revision. Era is instance state ΓÇö a serving entry (`createMcpHandler`,
node_modules\@modelcontextprotocol\server\dist\mcp-BCJHyo7l.d.mts:3072:   * `initialize`-scoped value. The accessor remains functional where `createMcpHandler`
node_modules\@modelcontextprotocol\server\dist\mcp-BCJHyo7l.d.mts:3082:   * `initialize`-scoped value. The accessor remains functional where `createMcpHandler`
node_modules\@modelcontextprotocol\server\dist\stdio.d.mts:2:import { c as McpServerFactory } from "./createMcpHandler-DzlXH0KL.mjs";

D:\piaic-mcp\learn-mcp\step-04-auth>findstr /s /n /i "AuthInfo" node_modules\@modelcontextprotocol\server\dist\*.d.mts
node_modules\@modelcontextprotocol\server\dist\createMcpHandler-DzlXH0KL.d.mts:1:import { Er as MessageExtraInfo, J as Transport, Tr as MessageClassification, Y as TransportSendOptions, _ as Server, a as McpServer, er as JSONRPCMessage, nr as JSONRPCRequest, tr as JSONRPCNotification, zt as AuthInfo } from "./mcp-BCJHyo7l.mjs";
node_modules\@modelcontextprotocol\server\dist\createMcpHandler-DzlXH0KL.d.mts:40:  authInfo?: AuthInfo;
node_modules\@modelcontextprotocol\server\dist\createMcpHandler-DzlXH0KL.d.mts:203: * keyed off `authInfo`, or a factory that registers extra surface only for one
node_modules\@modelcontextprotocol\server\dist\createMcpHandler-DzlXH0KL.d.mts:221:  authInfo?: AuthInfo;
node_modules\@modelcontextprotocol\server\dist\createMcpHandler-DzlXH0KL.d.mts:241:  authInfo?: AuthInfo;
node_modules\@modelcontextprotocol\server\dist\createMcpHandler-DzlXH0KL.d.mts:491: * The entry performs no token verification: `authInfo` given to `fetch` is
node_modules\@modelcontextprotocol\server\dist\index.d.mts:1:import { $ as isSpecType, $a as OAuthTokens, $i as TextContent, $n as JSONRPCErrorResponse, $r as ReadResourceRequest, $t as ClientResult, A as CacheHint, Aa as SUBSCRIPTION_ID_META_KEY, Ai as ServerNotification, An as GetTaskPayloadRequest, Ar as ModelHint, At as InboundHttpRequest, B as Protocol, Ba as OAuthError, Bi as SubscriptionsAcknowledgedNotification, Bn as InitializeRequestParams, Br as PaginatedResult, Bt as BaseMetadata, C as InMemoryTransport, Ca as LATEST_PROTOCOL_VERSION, Ci as Role, Cn as ElicitationCompleteNotificationParams, Cr as LoggingMessageNotification, Ct as inputRequired, D as STDIO_DEFAULT_MAX_BUFFER_SIZE, Da as PROTOCOL_VERSION_META_KEY, Di as SamplingMessage, Dn as GetPromptRequest, Dr as MetaObject, Dt as StandardSchemaV1Sync, E as ReadBuffer, Ea as PARSE_ERROR, Ei as SamplingContent, En as EnumSchema, Er as MessageExtraInfo, Et as StandardSchemaV1, F as BaseContext, Fa as resourceUrlFromServerUrl, Fi as SingleSelectEnumSchema, Fn as Icon, Fr as NotificationParams, Ft as InboundValidationRung, G as ServerContext, Ga as OAuthClientInformationFull, Gi as SubscriptionsListenResultMeta, Gn as InputRequiredResult, Gr as ProgressNotification, Gt as CallToolResult, H as RequestHandlerSchemas, Ha as AuthorizationServerMetadata, Hi as SubscriptionsListenRequest, Hn as InitializedNotification, Hr as PingRequest, Ht as BooleanSchema, I as ClientContext, Ia as SdkError, Ii as StringSchema, In as Icons, Ir as NotificationTypeMap, It as classifyInboundRequest, J as Transport, Ja as OAuthClientRegistrationError, Ji as TaskCreationParams, Jn as InternalError, Jr as Prompt, Jt as CancelledNotification, K as mergeCapabilities, Ka as OAuthClientInformationMixed, Ki as Task, Kn as InputResponse, Kr as ProgressNotificationParams, Kt as CancelTaskRequest, L as DEFAULT_REQUEST_TIMEOUT_MSEC, La as SdkErrorCode, Li as SubscribeRequest, Ln as ImageContent, Lr as NumberSchema, Lt as Annotations, M as ProtocolEra, Ma as TRACEPARENT_META_KEY, Mi as ServerResult, Mn as GetTaskRequest, Mr as MultiSelectEnumSchema, Mt as InboundLegacyRoute, N as getDisplayName, Na as TRACESTATE_META_KEY, Ni as SetLevelRequest, Nn as GetTaskResult, Nr as Notification, Nt as InboundLegacyRouteReason, O as deserializeMessage, Oa as RELATED_TASK_META_KEY, Oi as SamplingMessageContentBlock, On as GetPromptRequestParams, Or as MethodNotFoundError, Ot as StandardSchemaWithJSON, P as isJsonContentType, Pa as checkResourceAllowed, Pi as SetLevelRequestParams, Pn as HandlerResultTypeMap, Pr as NotificationMethod, Pt as InboundModernRoute, Q as SpecTypes, Qa as OAuthTokenRevocationRequest, Qi as TaskStatusNotificationParams, Qn as JSONObject, Qr as PromptReference, Qt as ClientRequest, R as NotificationOptions, Ra as SdkHttpError, Ri as SubscribeRequestParams, Rn as Implementation, Rr as PaginatedRequest, Rt as AudioContent, S as preloadSchemas, Sa as JSONRPC_VERSION, Si as ResultTypeMap, Sn as ElicitationCompleteNotification, Sr as LoggingLevel, St as acceptedContent, T as Variables, Ta as METHOD_NOT_FOUND, Ti as RootsListChangedNotification, Tn as EmptyResult, Tr as MessageClassification, Tt as ElicitInputParams, U as RequestOptions, Ua as IdJagTokenExchangeResponse, Ui as SubscriptionsListenRequestParams, Un as InputRequest, Ur as PrimitiveSchemaDefinition, Ut as CallToolRequest, V as ProtocolOptions, Va as OAuthErrorCode, Vi as SubscriptionsAcknowledgedNotificationParams, Vn as InitializeResult, Vr as ParseError, Vt as BlobResourceContents, W as RequestStateAccessor, Wa as OAuthClientInformation, Wi as SubscriptionsListenResult, Wn as InputRequests, Wr as Progress, Wt as CallToolRequestParams, X as createFetchWithInit, Xa as OAuthMetadata, Xi as TaskStatus, Xn as InvalidRequestError, Xr as PromptListChangedNotification, Xt as ClientCapabilities, Y as TransportSendOptions, Ya as OAuthErrorResponse, Yi as TaskMetadata, Yn as InvalidParamsError, Yr as PromptArgument, Yt as CancelledNotificationParams, Z as SpecTypeName, Za as OAuthProtectedResourceMetadata, Zi as TaskStatusNotification, Zn as JSONArray, Zr as PromptMessage, Zt as ClientNotification, _ as Server, _a as CLIENT_INFO_META_KEY, _i as ResourceTemplateType, _n as ElicitRequest, _r as ListRootsResult, _t as UnsupportedProtocolVersionError, a as McpServer, aa as ToolChoice, ai as RequestMeta, an as CompleteResult, ar as JSONValue, at as isInitializedNotification, b as ScopeChallengeHandler, ba as INVALID_PARAMS, bi as Result, bn as ElicitRequestURLParams, br as ListToolsRequest, bt as InputRequiredSpec, c as ReadResourceCallback, ca as ToolResultContent, ci as RequestMethod, cn as CreateMessageRequestParams, cr as ListChangedHandlers, ct as isJSONRPCNotification, d as RegisteredResource, da as UnsubscribeRequestParams, di as Resource, dn as CreateMessageResult, dr as ListPromptsResult, dt as isJSONRPCResultResponse, ea as TextResourceContents, ei as ReadResourceRequestParams, en as CompatibilityCallToolResult, eo as OpenIdProviderDiscoveryMetadata, er as JSONRPCMessage, et as specTypeSchemas, f as RegisteredResourceTemplate, fa as UnsupportedProtocolVersionErrorData, fi as ResourceContents, fn as CreateMessageResultWithTools, fr as ListResourceTemplatesRequest, ft as isTaskAugmentedRequestParams, g as ToolCallback, ga as CLIENT_CAPABILITIES_META_KEY, gi as ResourceTemplateReference, gn as DiscoverResult, gr as ListRootsRequest, gt as ResourceNotFoundError, h as ResourceTemplate, ha as BAGGAGE_META_KEY, hi as ResourceRequestParams, hn as DiscoverRequest, hr as ListResourcesResult, ht as ProtocolError, i as ListResourcesCallback, ia as ToolAnnotations, ii as RequestId, in as CompleteRequestResourceTemplate, ir as JSONRPCResultResponse, it as isInitializeRequest, j as CacheScope, ja as SUPPORTED_PROTOCOL_VERSIONS, ji as ServerRequest, jn as GetTaskPayloadResult, jr as ModelPreferences, jt as InboundLadderRejection, k as serializeMessage, ka as SERVER_INFO_META_KEY, ki as ServerCapabilities, kn as GetPromptResult, kr as MissingRequiredClientCapabilityErrorData, kt as InboundClassificationOutcome, l as ReadResourceTemplateCallback, la as ToolUseContent, li as RequestParams, ln as CreateMessageRequestParamsBase, lr as ListChangedOptions, lt as isJSONRPCRequest, m as ResourceMetadata, ma as UntitledSingleSelectEnumSchema, mi as ResourceListChangedNotification, mn as Cursor, mr as ListResourcesRequest, mt as MissingRequiredClientCapabilityError, n as BaseToolCallback, na as TitledSingleSelectEnumSchema, ni as RelatedTaskMetadata, nn as CompleteRequestParams, no as StoredOAuthClientInformation, nr as JSONRPCRequest, nt as assertCompleteRequestResourceTemplate, o as McpServerOptions, oa as ToolExecution, oi as RequestMetaEnvelope, on as ContentBlock, or as LegacyTitledEnumSchema, ot as isInputRequiredResult, p as RegisteredTool, pa as UntitledMultiSelectEnumSchema, pi as ResourceLink, pn as CreateTaskResult, pr as ListResourceTemplatesResult, pt as parseJSONRPCMessage, q as FetchLike, qa as OAuthClientMetadata, qi as TaskAugmentedRequestParams, qn as InputResponses, qr as ProgressToken, qt as CancelTaskResult, r as CompleteResourceTemplateCallback, ra as Tool, ri as Request$1, rn as CompleteRequestPrompt, ro as StoredOAuthTokens, rr as JSONRPCResponse, rt as isCallToolResult, s as PromptCallback, sa as ToolListChangedNotification, si as RequestMetaObject, sn as CreateMessageRequest, sr as ListChangedCallback, st as isJSONRPCErrorResponse, t as AnyToolHandler, ta as TitledMultiSelectEnumSchema, ti as ReadResourceResult, tn as CompleteRequest, to as OpenIdProviderMetadata, tr as JSONRPCNotification, tt as assertCompleteRequestPrompt, u as RegisteredPrompt, ua as UnsubscribeRequest, ui as RequestTypeMap, un as CreateMessageRequestParamsWithTools, ur as ListPromptsRequest, ut as isJSONRPCResponse, v as ServerOptions, va as DEFAULT_NEGOTIATED_PROTOCOL_VERSION, vi as ResourceUpdatedNotification, vn as ElicitRequestFormParams, vr as ListTasksRequest, vt as UrlElicitationRequiredError, w as UriTemplate, wa as LOG_LEVEL_META_KEY, wi as Root, wn as EmbeddedResource, wr as LoggingMessageNotificationParams, wt as inputResponse, x as requireScopes, xa as INVALID_REQUEST, xi as ResultMetaObject, xn as ElicitResult, xr as ListToolsResult, xt as InputResponseView, y as ScopeChallenge, ya as INTERNAL_ERROR, yi as ResourceUpdatedNotificationParams, yn as ElicitRequestParams, yr as ListTasksResult, yt as ProtocolErrorCode, z as ProgressCallback, za as SdkHttpErrorData, zi as SubscriptionFilter, zn as InitializeRequest, zr as PaginatedRequestParams, zt as AuthInfo } from "./mcp-BCJHyo7l.mjs";
node_modules\@modelcontextprotocol\server\dist\index.d.mts:57: * token and return the resulting {@link AuthInfo}, which the serving entry
node_modules\@modelcontextprotocol\server\dist\index.d.mts:58: * surfaces to MCP request handlers via `ctx.http.authInfo`.
node_modules\@modelcontextprotocol\server\dist\index.d.mts:73:   * `AuthInfo.expiresAt` is unset (matches v1 behavior). Ensure your
node_modules\@modelcontextprotocol\server\dist\index.d.mts:77:  verifyAccessToken(token: string): Promise<AuthInfo>;
node_modules\@modelcontextprotocol\server\dist\index.d.mts:102:   * {@link AuthInfo} (`authInfo.resourceMetadataUrl`, unless the verifier
node_modules\@modelcontextprotocol\server\dist\index.d.mts:122:   * in `AuthInfo.resource`. The two are compared as strings, ignoring a
node_modules\@modelcontextprotocol\server\dist\index.d.mts:125:   * fill `AuthInfo.resource`, for example from the token's `aud` claim.
node_modules\@modelcontextprotocol\server\dist\index.d.mts:126:   * When unset, `AuthInfo.resource` is not compared with anything.
node_modules\@modelcontextprotocol\server\dist\index.d.mts:132: * the verified {@link AuthInfo}.
node_modules\@modelcontextprotocol\server\dist\index.d.mts:144:declare function verifyBearerToken(authorizationHeader: string | null | undefined, options: VerifyBearerTokenOptions): Promise<AuthInfo>;
node_modules\@modelcontextprotocol\server\dist\index.d.mts:162: * returned gate resolves to the verified {@link AuthInfo}, or to the
node_modules\@modelcontextprotocol\server\dist\index.d.mts:170: *     const auth: AuthInfo | Response = await gate(request);
node_modules\@modelcontextprotocol\server\dist\index.d.mts:172: *     return handler.fetch(request, { authInfo: auth });
node_modules\@modelcontextprotocol\server\dist\index.d.mts:176:declare function requireBearerAuth(options: VerifyBearerTokenOptions): (request: Request) => Promise<AuthInfo | Response>;
node_modules\@modelcontextprotocol\server\dist\index.d.mts:384:   * bind: ctx => `${ctx.mcpReq.method}\0${ctx.http?.authInfo?.clientId ?? ''}`
node_modules\@modelcontextprotocol\server\dist\index.d.mts:594:  authInfo?: AuthInfo;
node_modules\@modelcontextprotocol\server\dist\index.d.mts:810:export { Annotations, type AnyToolHandler, AudioContent, AuthInfo, type AuthMetadataOptions, type AuthorizationServerMetadata, BAGGAGE_META_KEY, type BaseContext, BaseMetadata, type BaseToolCallback, type BearerAuthOptions, BlobResourceContents, BooleanSchema, CLIENT_CAPABILITIES_META_KEY, CLIENT_INFO_META_KEY, type CacheHint, type CacheScope, CallToolRequest, CallToolRequestParams, CallToolResult, CancelTaskRequest, CancelTaskResult, CancelledNotification, CancelledNotificationParams, ClientCapabilities, type ClientContext, ClientNotification, ClientRequest, ClientResult, CompatibilityCallToolResult, type CompletableSchema, type CompleteCallback, CompleteRequest, CompleteRequestParams, CompleteRequestPrompt, CompleteRequestResourceTemplate, type CompleteResourceTemplateCallback, CompleteResult, ContentBlock, type CreateMcpHandlerOptions, CreateMessageRequest, CreateMessageRequestParams, CreateMessageRequestParamsBase, CreateMessageRequestParamsWithTools, CreateMessageResult, CreateMessageResultWithTools, CreateTaskResult, Cursor, DEFAULT_MAX_REQUEST_BODY_SIZE, DEFAULT_NEGOTIATED_PROTOCOL_VERSION, DEFAULT_REQUEST_TIMEOUT_MSEC, DiscoverRequest, DiscoverResult, type ElicitInputParams, ElicitRequest, ElicitRequestFormParams, ElicitRequestParams, ElicitRequestURLParams, ElicitResult, ElicitationCompleteNotification, ElicitationCompleteNotificationParams, EmbeddedResource, EmptyResult, EnumSchema, type EventId, type EventStore, type FetchLike, GetPromptRequest, GetPromptRequestParams, GetPromptResult, GetTaskPayloadRequest, GetTaskPayloadResult, GetTaskRequest, GetTaskResult, type HandleRequestOptions, HandlerResultTypeMap, type HostHeaderValidationResult, INTERNAL_ERROR, INVALID_PARAMS, INVALID_REQUEST, Icon, Icons, type IdJagTokenExchangeResponse, ImageContent, Implementation, InMemoryServerEventBus, InMemoryTransport, type InboundClassificationOutcome, type InboundHttpRequest, type InboundLadderRejection, type InboundLegacyRoute, type InboundLegacyRouteReason, type InboundModernRoute, type InboundValidationRung, InitializeRequest, InitializeRequestParams, InitializeResult, InitializedNotification, InputRequest, InputRequests, InputRequiredResult, type InputRequiredSpec, InputResponse, type InputResponseView, InputResponses, InternalError, InvalidParamsError, InvalidRequestError, type IsLegacyRequestOptions, JSONArray, JSONObject, JSONRPCErrorResponse, JSONRPCMessage, JSONRPCNotification, JSONRPCRequest, JSONRPCResponse, JSONRPCResultResponse, JSONRPC_VERSION, JSONValue, type JsonSchemaType, type JsonSchemaValidator, type JsonSchemaValidatorResult, LATEST_PROTOCOL_VERSION, LOG_LEVEL_META_KEY, type LegacyHttpHandler, type LegacyStatelessFallbackOptions, LegacyTitledEnumSchema, ListChangedCallback, ListChangedHandlers, ListChangedOptions, ListPromptsRequest, ListPromptsResult, ListResourceTemplatesRequest, ListResourceTemplatesResult, type ListResourcesCallback, ListResourcesRequest, ListResourcesResult, ListRootsRequest, ListRootsResult, ListTasksRequest, ListTasksResult, ListToolsRequest, ListToolsResult, LoggingLevel, LoggingMessageNotification, LoggingMessageNotificationParams, METHOD_NOT_FOUND, type McpHandlerRequestOptions, type McpHttpHandler, type McpRequestContext, McpServer, type McpServerFactory, type McpServerOptions, MessageClassification, MessageExtraInfo, MetaObject, MethodNotFoundError, MissingRequiredClientCapabilityError, MissingRequiredClientCapabilityErrorData, ModelHint, ModelPreferences, MultiSelectEnumSchema, Notification, NotificationMethod, type NotificationOptions, NotificationParams, NotificationTypeMap, NumberSchema, type OAuthClientInformation, type OAuthClientInformationFull, type OAuthClientInformationMixed, type OAuthClientMetadata, type OAuthClientRegistrationError, OAuthError, OAuthErrorCode, type OAuthErrorResponse, type OAuthMetadata, type OAuthProtectedResourceMetadata, type OAuthTokenRevocationRequest, type OAuthTokenVerifier, type OAuthTokens, type OpenIdProviderDiscoveryMetadata, type OpenIdProviderMetadata, type OriginValidationResult, PARSE_ERROR, PROTOCOL_VERSION_META_KEY, PaginatedRequest, PaginatedRequestParams, PaginatedResult, ParseError, PerRequestHTTPServerTransport, type PerRequestHTTPServerTransportOptions, type PerRequestMessageExtra, type PerRequestResponseMode, PingRequest, PrimitiveSchemaDefinition, Progress, type ProgressCallback, ProgressNotification, ProgressNotificationParams, ProgressToken, Prompt, PromptArgument, type PromptCallback, PromptListChangedNotification, PromptMessage, PromptReference, Protocol, type ProtocolEra, ProtocolError, ProtocolErrorCode, type ProtocolOptions, RELATED_TASK_META_KEY, ReadBuffer, type ReadResourceCallback, ReadResourceRequest, ReadResourceRequestParams, ReadResourceResult, type ReadResourceTemplateCallback, type RegisteredPrompt, type RegisteredResource, type RegisteredResourceTemplate, type RegisteredTool, RelatedTaskMetadata, Request$1 as Request, type RequestHandlerSchemas, RequestId, RequestMeta, RequestMetaEnvelope, RequestMetaObject, RequestMethod, type RequestOptions, RequestParams, type RequestStateAccessor, type RequestStateCodec, type RequestStateCodecOptions, RequestTypeMap, Resource, ResourceContents, ResourceLink, ResourceListChangedNotification, type ResourceMetadata, ResourceNotFoundError, ResourceRequestParams, ResourceTemplate, ResourceTemplateReference, ResourceTemplateType, ResourceUpdatedNotification, ResourceUpdatedNotificationParams, Result, ResultMetaObject, ResultTypeMap, Role, Root, RootsListChangedNotification, SERVER_INFO_META_KEY, STDIO_DEFAULT_MAX_BUFFER_SIZE, SUBSCRIPTION_ID_META_KEY, SUPPORTED_PROTOCOL_VERSIONS, SamplingContent, SamplingMessage, SamplingMessageContentBlock, type ScopeChallenge, type ScopeChallengeHandler, SdkError, SdkErrorCode, SdkHttpError, type SdkHttpErrorData, Server, ServerCapabilities, type ServerContext, type ServerEvent, type ServerEventBus, ServerNotification, type ServerNotifier, type ServerOptions, ServerRequest, ServerResult, SetLevelRequest, SetLevelRequestParams, SingleSelectEnumSchema, type SpecTypeName, type SpecTypes, type StandardSchemaV1, type StandardSchemaV1Sync, type StandardSchemaWithJSON, type StoredOAuthClientInformation, type StoredOAuthTokens, type StreamId, StringSchema, SubscribeRequest, SubscribeRequestParams, SubscriptionFilter, SubscriptionsAcknowledgedNotification, SubscriptionsAcknowledgedNotificationParams, SubscriptionsListenRequest, SubscriptionsListenRequestParams, SubscriptionsListenResult, SubscriptionsListenResultMeta, TRACEPARENT_META_KEY, TRACESTATE_META_KEY, Task, TaskAugmentedRequestParams, TaskCreationParams, TaskMetadata, TaskStatus, TaskStatusNotification, TaskStatusNotificationParams, TextContent, TextResourceContents, TitledMultiSelectEnumSchema, TitledSingleSelectEnumSchema, Tool, ToolAnnotations, type ToolCallback, ToolChoice, ToolExecution, ToolListChangedNotification, ToolResultContent, ToolUseContent, type Transport, type TransportSendOptions, UnsubscribeRequest, UnsubscribeRequestParams, UnsupportedProtocolVersionError, UnsupportedProtocolVersionErrorData, UntitledMultiSelectEnumSchema, UntitledSingleSelectEnumSchema, UriTemplate, UrlElicitationRequiredError, type Variables, type VerifyBearerTokenOptions, WebStandardStreamableHTTPServerTransport, type WebStandardStreamableHTTPServerTransportOptions, acceptedContent, assertCompleteRequestPrompt, assertCompleteRequestResourceTemplate, bearerAuthChallengeResponse, buildOAuthProtectedResourceMetadata, checkResourceAllowed, classifyInboundRequest, completable, createFetchWithInit, createMcpHandler, createRequestStateCodec, deserializeMessage, fromJsonSchema, getDisplayName, getOAuthProtectedResourceMetadataUrl, hostHeaderValidationResponse, inputRequired, inputResponse, isCallToolResult, isCompletable, isInitializeRequest, isInitializedNotification, isInputRequiredResult, isJSONRPCErrorResponse, isJSONRPCNotification, isJSONRPCRequest, isJSONRPCResponse, isJSONRPCResultResponse, isJsonContentType, isLegacyRequest, isSpecType, isTaskAugmentedRequestParams, type jsonSchemaValidator, legacyStatelessFallback, localhostAllowedHostnames, localhostAllowedOrigins, mergeCapabilities, oauthMetadataResponse, originValidationResponse, parseJSONRPCMessage, preloadSchemas, readRequestBody, requireBearerAuth, requireScopes, resourceUrlFromServerUrl, serializeMessage, specTypeSchemas, validateHostHeader, validateOriginHeader, verifyBearerToken };
node_modules\@modelcontextprotocol\server\dist\mcp-BCJHyo7l.d.mts:774:interface AuthInfo {
node_modules\@modelcontextprotocol\server\dist\mcp-BCJHyo7l.d.mts:953:  authInfo?: AuthInfo;
node_modules\@modelcontextprotocol\server\dist\mcp-BCJHyo7l.d.mts:1969:   * Includes the {@linkcode MessageExtraInfo.request | request} and {@linkcode MessageExtraInfo.authInfo | authInfo} if the transport is authenticated.
node_modules\@modelcontextprotocol\server\dist\mcp-BCJHyo7l.d.mts:2213:    authInfo?: AuthInfo;
node_modules\@modelcontextprotocol\server\dist\mcp-BCJHyo7l.d.mts:2758:    authInfo?: AuthInfo;
node_modules\@modelcontextprotocol\server\dist\mcp-BCJHyo7l.d.mts:2773:    authInfo?: AuthInfo;
node_modules\@modelcontextprotocol\server\dist\mcp-BCJHyo7l.d.mts:2812:  authInfo?: AuthInfo;
node_modules\@modelcontextprotocol\server\dist\mcp-BCJHyo7l.d.mts:3681:export { isSpecType as $, OAuthTokens as $a, TextContent as $i, JSONRPCErrorResponse as $n, ReadResourceRequest as $r, ClientResult as $t, CacheHint as A, SUBSCRIPTION_ID_META_KEY as Aa, ServerNotification as Ai, GetTaskPayloadRequest as An, ModelHint as Ar, InboundHttpRequest as At, Protocol as B, OAuthError as Ba, SubscriptionsAcknowledgedNotification as Bi, InitializeRequestParams as Bn, PaginatedResult as Br, BaseMetadata as Bt, InMemoryTransport as C, LATEST_PROTOCOL_VERSION as Ca, Role as Ci, ElicitationCompleteNotificationParams as Cn, LoggingMessageNotification as Cr, inputRequired as Ct, STDIO_DEFAULT_MAX_BUFFER_SIZE as D, PROTOCOL_VERSION_META_KEY as Da, SamplingMessage as Di, GetPromptRequest as Dn, MetaObject as Dr, StandardSchemaV1Sync as Dt, ReadBuffer as E, PARSE_ERROR as Ea, SamplingContent as Ei, EnumSchema as En, MessageExtraInfo as Er, StandardSchemaV1 as Et, BaseContext as F, resourceUrlFromServerUrl as Fa, SingleSelectEnumSchema as Fi, Icon as Fn, NotificationParams as Fr, InboundValidationRung as Ft, ServerContext as G, OAuthClientInformationFull as Ga, SubscriptionsListenResultMeta as Gi, InputRequiredResult as Gn, ProgressNotification as Gr, CallToolResult as Gt, RequestHandlerSchemas as H, AuthorizationServerMetadata as Ha, SubscriptionsListenRequest as Hi, InitializedNotification as Hn, PingRequest as Hr, BooleanSchema as Ht, ClientContext as I, SdkError as Ia, StringSchema as Ii, Icons as In, NotificationTypeMap as Ir, classifyInboundRequest as It, Transport as J, OAuthClientRegistrationError as Ja, TaskCreationParams as Ji, InternalError as Jn, Prompt as Jr, CancelledNotification as Jt, mergeCapabilities as K, OAuthClientInformationMixed as Ka, Task as Ki, InputResponse as Kn, ProgressNotificationParams as Kr, CancelTaskRequest as Kt, DEFAULT_REQUEST_TIMEOUT_MSEC as L, SdkErrorCode as La, SubscribeRequest as Li, ImageContent as Ln, NumberSchema as Lr, Annotations as Lt, ProtocolEra as M, TRACEPARENT_META_KEY as Ma, ServerResult as Mi, GetTaskRequest as Mn, MultiSelectEnumSchema as Mr, InboundLegacyRoute as Mt, getDisplayName as N, TRACESTATE_META_KEY as Na, SetLevelRequest as Ni, GetTaskResult as Nn, Notification as Nr, InboundLegacyRouteReason as Nt, deserializeMessage as O, RELATED_TASK_META_KEY as Oa, SamplingMessageContentBlock as Oi, GetPromptRequestParams as On, MethodNotFoundError as Or, StandardSchemaWithJSON as Ot, isJsonContentType as P, checkResourceAllowed as Pa, SetLevelRequestParams as Pi, HandlerResultTypeMap as Pn, NotificationMethod as Pr, InboundModernRoute as Pt, SpecTypes as Q, OAuthTokenRevocationRequest as Qa, TaskStatusNotificationParams as Qi, JSONObject as Qn, PromptReference as Qr, ClientRequest as Qt, NotificationOptions as R, SdkHttpError as Ra, SubscribeRequestParams as Ri, Implementation as Rn, PaginatedRequest as Rr, AudioContent as Rt, preloadSchemas as S, JSONRPC_VERSION as Sa, ResultTypeMap as Si, ElicitationCompleteNotification as Sn, LoggingLevel as Sr, acceptedContent as St, Variables as T, METHOD_NOT_FOUND as Ta, RootsListChangedNotification as Ti, EmptyResult as Tn, MessageClassification as Tr, ElicitInputParams as Tt, RequestOptions as U, IdJagTokenExchangeResponse as Ua, SubscriptionsListenRequestParams as Ui, InputRequest as Un, PrimitiveSchemaDefinition as Ur, CallToolRequest as Ut, ProtocolOptions as V, OAuthErrorCode as Va, SubscriptionsAcknowledgedNotificationParams as Vi, InitializeResult as Vn, ParseError as Vr, BlobResourceContents as Vt, RequestStateAccessor as W, OAuthClientInformation as Wa, SubscriptionsListenResult as Wi, InputRequests as Wn, Progress as Wr, CallToolRequestParams as Wt, createFetchWithInit as X, OAuthMetadata as Xa, TaskStatus as Xi, InvalidRequestError as Xn, PromptListChangedNotification as Xr, ClientCapabilities as Xt, TransportSendOptions as Y, OAuthErrorResponse as Ya, TaskMetadata as Yi, InvalidParamsError as Yn, PromptArgument as Yr, CancelledNotificationParams as Yt, SpecTypeName as Z, OAuthProtectedResourceMetadata as Za, TaskStatusNotification as Zi, JSONArray as Zn, PromptMessage as Zr, ClientNotification as Zt, Server as _, CLIENT_INFO_META_KEY as _a, ResourceTemplateType as _i, ElicitRequest as _n, ListRootsResult as _r, UnsupportedProtocolVersionError as _t, McpServer as a, ToolChoice as aa, RequestMeta as ai, CompleteResult as an, JSONValue as ar, isInitializedNotification as at, ScopeChallengeHandler as b, INVALID_PARAMS as ba, Result$1 as bi, ElicitRequestURLParams as bn, ListToolsRequest as br, InputRequiredSpec as bt, ReadResourceCallback as c, ToolResultContent as ca, RequestMethod as ci, CreateMessageRequestParams as cn, ListChangedHandlers as cr, isJSONRPCNotification as ct, RegisteredResource as d, UnsubscribeRequestParams as da, Resource as di, CreateMessageResult as dn, ListPromptsResult as dr, isJSONRPCResultResponse as dt, TextResourceContents as ea, ReadResourceRequestParams as ei, CompatibilityCallToolResult as en, OpenIdProviderDiscoveryMetadata as eo, JSONRPCMessage as er, specTypeSchemas as et, RegisteredResourceTemplate as f, UnsupportedProtocolVersionErrorData as fa, ResourceContents as fi, CreateMessageResultWithTools as fn, ListResourceTemplatesRequest as fr, isTaskAugmentedRequestParams as ft, ToolCallback as g, CLIENT_CAPABILITIES_META_KEY as ga, ResourceTemplateReference as gi, DiscoverResult as gn, ListRootsRequest as gr, ResourceNotFoundError as gt, ResourceTemplate as h, BAGGAGE_META_KEY as ha, ResourceRequestParams as hi, DiscoverRequest as hn, ListResourcesResult as hr, ProtocolError as ht, ListResourcesCallback as i, ToolAnnotations as ia, RequestId as ii, CompleteRequestResourceTemplate as in, JSONRPCResultResponse as ir, isInitializeRequest as it, CacheScope as j, SUPPORTED_PROTOCOL_VERSIONS as ja, ServerRequest as ji, GetTaskPayloadResult as jn, ModelPreferences as jr, InboundLadderRejection as jt, serializeMessage as k, SERVER_INFO_META_KEY as ka, ServerCapabilities as ki, GetPromptResult as kn, MissingRequiredClientCapabilityErrorData as kr, InboundClassificationOutcome as kt, ReadResourceTemplateCallback as l, ToolUseContent as la, RequestParams as li, CreateMessageRequestParamsBase as ln, ListChangedOptions as lr, isJSONRPCRequest as lt, ResourceMetadata as m, UntitledSingleSelectEnumSchema as ma, ResourceListChangedNotification as mi, Cursor as mn, ListResourcesRequest as mr, MissingRequiredClientCapabilityError as mt, BaseToolCallback as n, TitledSingleSelectEnumSchema as na, RelatedTaskMetadata as ni, CompleteRequestParams as nn, StoredOAuthClientInformation as no, JSONRPCRequest as nr, assertCompleteRequestResourceTemplate as nt, McpServerOptions as o, ToolExecution as oa, RequestMetaEnvelope as oi, ContentBlock as on, LegacyTitledEnumSchema as or, isInputRequiredResult as ot, RegisteredTool as p, UntitledMultiSelectEnumSchema as pa, ResourceLink as pi, CreateTaskResult as pn, ListResourceTemplatesResult as pr, parseJSONRPCMessage as pt, FetchLike as q, OAuthClientMetadata as qa, TaskAugmentedRequestParams as qi, InputResponses as qn, ProgressToken as qr, CancelTaskResult as qt, CompleteResourceTemplateCallback as r, Tool as ra, Request as ri, CompleteRequestPrompt as rn, StoredOAuthTokens as ro, JSONRPCResponse as rr, isCallToolResult as rt, PromptCallback as s, ToolListChangedNotification as sa, RequestMetaObject as si, CreateMessageRequest as sn, ListChangedCallback as sr, isJSONRPCErrorResponse as st, AnyToolHandler as t, TitledMultiSelectEnumSchema as ta, ReadResourceResult as ti, CompleteRequest as tn, OpenIdProviderMetadata as to, JSONRPCNotification as tr, assertCompleteRequestPrompt as tt, RegisteredPrompt as u, UnsubscribeRequest as ua, RequestTypeMap as ui, CreateMessageRequestParamsWithTools as un, ListPromptsRequest as ur, isJSONRPCResponse as ut, ServerOptions as v, DEFAULT_NEGOTIATED_PROTOCOL_VERSION as va, ResourceUpdatedNotification as vi, ElicitRequestFormParams as vn, ListTasksRequest as vr, UrlElicitationRequiredError as vt, UriTemplate as w, LOG_LEVEL_META_KEY as wa, Root as wi, EmbeddedResource as wn, LoggingMessageNotificationParams as wr, inputResponse as wt, requireScopes as x, INVALID_REQUEST as xa, ResultMetaObject as xi, ElicitResult as xn, ListToolsResult as xr, InputResponseView as xt, ScopeChallenge as y, INTERNAL_ERROR as ya, ResourceUpdatedNotificationParams as yi, ElicitRequestParams as yn, ListTasksResult as yr, ProtocolErrorCode as yt, ProgressCallback as z, SdkHttpErrorData as za, SubscriptionFilter as zi, InitializeRequest as zn, PaginatedRequestParams as zr, AuthInfo as zt };

D:\piaic-mcp\learn-mcp\step-04-auth>type node_modules\@better-auth\mcp\dist\index.d.mts
import { OAuthOptions, Scope, oauthProvider } from "@better-auth/oauth-provider";
import { DpopReplayAuthContext, DpopReplayStore } from "better-auth/oauth2";
import { AuthContext, Awaitable } from "@better-auth/core";
import { JWTPayload, JWTVerifyOptions } from "jose";
import { BetterAuthOptions } from "better-auth/types";
interface McpProtectedRequestHandlerOptions {
  /** Expected authorization-server issuer for the access token. */
  issuer: string;
  /** Canonical MCP protected-resource URL expected in the token audience. */
  audience: string;
  /**
   * Additional JOSE verification constraints. `issuer` and `audience` remain
   * authoritative from the top-level fields.
   */
  jwtVerifyOptions?: Omit<JWTVerifyOptions, "issuer" | "audience">;
  /** URL of the authorization server's JSON Web Key Set. */
  jwksUrl?: string;
  /** Remote introspection settings for opaque or remotely checked tokens. */
  remoteVerify?: {
    introspectUrl: string;
    clientId: string;
    clientSecret: string;
    force?: boolean;
    allowMissingAudience?: boolean;
  };
  /** Scopes every accepted access token must satisfy. */
  requiredScopes?: readonly string[];
  /**
   * Scopes to advertise in unauthenticated `WWW-Authenticate` challenges.
   * Defaults to `requiredScopes`.
   */
  challengeScopes?: readonly string[];
  /** Custom required-scope matcher. Defaults to exact membership. */
  isScopeSatisfied?: (requiredScope: string, grantedScopes: ReadonlySet<string>) => boolean;
  /** DPoP proof validation and replay-protection settings. */
  dpop?: {
    proofMaxAgeSeconds?: number;
    signingAlgorithms?: readonly string[];
    /**
     * Store that rejects a DPoP proof that was already used.
     *
     * Unlike `requireMcpAuth`, this handler has no auth instance to store
     * proofs in, so it defaults to a process-local in-memory store. That is
     * safe only for a single long-lived instance. For multiple instances or
     * serverless, pass a shared store, such as
     * `createDpopReplayStore(await auth.$context)` from `better-auth/oauth2`.
     */
    replayStore?: DpopReplayStore;
  };
}
type McpRequestHandler = (request: Request, accessTokenClaims: JWTPayload) => Awaitable<Response>;
/**
 * A request middleware handler that verifies an MCP access token and responds
 * with an RFC 9728 `WWW-Authenticate` header for unauthenticated requests.
 * When `options.requiredScopes` is set, tokens missing a required scope receive
 * a 403 with an RFC 6750 `insufficient_scope` challenge naming them instead.
 *
 * @external
 */
export declare const createMcpProtectedRequestHandler: (options: McpProtectedRequestHandlerOptions, handler: McpRequestHandler) => (request: Request) => Promise<Response>;
/**
 * Options for the {@link mcp} plugin: the full OAuth provider configuration plus
 * the MCP resource identifier.
 */
interface McpOptions extends OAuthOptions<Scope[]> {
  /**
   * Seconds that a rotated refresh token can be reused to receive the same
   * token response for the same effective scopes, requested resources, and
   * sender constraint.
   *
   * OAuth Provider remains strict by default. MCP overrides that default for
   * every client configured through this plugin so a retried refresh can
   * recover the response produced by an earlier request. Set to `0` to disable
   * the overlap window and keep strict replay handling.
   *
   * @default 30
   */
  refreshTokenReuseInterval?: NonNullable<OAuthOptions<Scope[]>["refreshTokenReuseInterval"]>;
  /**
   * The canonical protected resource identifier (RFC 8707 / RFC 9728) for this
   * MCP server. Issued tokens are audience-bound to it, and it is published as
   * `resource` in the protected resource metadata, added to `resources`, and
   * used as the expected token audience.
   *
   * Must be an HTTPS URL with no query, fragment, or credentials. HTTP is
   * accepted only on loopback hosts for local development.
   */
  resource: string;
}
/**
 * Model Context Protocol authorization server.
 *
 * `mcp()` is the OAuth 2.1 / OIDC provider ({@link oauthProvider}) configured for
 * MCP: it binds issued tokens to the MCP `resource`, links that resource to
 * newly registered clients, and, as the resource server, serves the RFC 9728
 * protected resource metadata so MCP clients discover and use it through
 * standard OAuth discovery. Client registration is opt-in: compose with
 * `cimd()` for Client ID Metadata Documents, or explicitly enable the OAuth
 * Provider dynamic-registration options.
 * It also defaults `refreshTokenReuseInterval` to 30 seconds for all MCP
 * clients, allowing a retried refresh to recover a rotated response. OAuth
 * Provider remains strict by default; set the MCP option to `0` to disable the
 * overlap window.
 * MCP 2026-07-28 pins Client ID Metadata Documents draft-00. Configure the
 * CIMD plugin with `metadataProfile: "mcp-2026-07-28"` and an application-owned
 * metadata-resource transport.
 * Because it is the OAuth provider, it cannot be combined with a separate
 * {@link oauthProvider}.
 *
 * @example
 * ```ts
 * import { betterAuth } from "better-auth";
 * import { jwt } from "better-auth/plugins";
 * import { cimd } from "@better-auth/cimd";
 * import { mcp } from "@better-auth/mcp";
 * import { fetchClientMetadataResource } from "./oauth-network";
 *
 * export const auth = betterAuth({
 *   plugins: [
 *     jwt(),
 *     mcp({
 *       loginPage: "/login",
 *       consentPage: "/consent",
 *       resource: "https://api.example.com/mcp",
 *     }),
 *     cimd({
 *       fetchClientMetadataResource,
 *       metadataProfile: "mcp-2026-07-28",
 *     }),
 *   ],
 * });
 * ```
 */
export declare const mcp: (options: McpOptions) => ReturnType<typeof oauthProvider>;
interface RequireMcpAuthOptions {
  /**
   * The protected resource identifier the access token must be bound to.
   * Defaults to the server's resolved base URL.
   */
  resource?: string;
  /**
   * Expected token issuer. Defaults to the server's resolved base URL. Override
   * when the JWT plugin is configured with a custom `jwt.issuer`.
   */
  issuer?: string;
  /**
   * URL of the authorization server's JWKS. When unset, the signing keys are
   * read from the auth instance in-process, without an HTTP request, or
   * fetched from the JWT plugin's `jwks.remoteUrl` when it sets one.
   */
  jwksUrl?: string;
  /**
   * Scopes to advertise in the `WWW-Authenticate` challenge (RFC 6750),
   * hinting which scopes the client should request. Defaults to the enforced
   * `requiredScopes` when those are set.
   */
  challengeScopes?: readonly string[];
  /**
   * Scopes the access token must include, enforced against the token's
   * `scope` claim. A token missing any of them is rejected with a 403 and an
   * RFC 6750 `insufficient_scope` challenge naming every missing scope, so MCP
   * clients can step up their authorization in one round-trip.
   */
  requiredScopes?: readonly string[];
  /** Custom required-scope matcher. Defaults to exact membership. */
  isScopeSatisfied?: (requiredScope: string, grantedScopes: ReadonlySet<string>) => boolean;
  /**
   * DPoP proof validation settings. By default the replay store is backed by
   * the auth instance's database adapter, so anti-replay holds across multiple
   * server instances. Override `replayStore` only to point at a different store.
   */
  dpop?: {
    proofMaxAgeSeconds?: number;
    signingAlgorithms?: readonly string[];
    replayStore?: DpopReplayStore;
  };
}
/**
 * Protects an MCP server route handler. Verifies the bearer access token
 * against the authorization server's JWKS (checking signature, issuer,
 * audience, and expiry) and forwards the verified JWT payload to the handler.
 * Unauthenticated requests receive a JSON-RPC 401 with the RFC 9728
 * `WWW-Authenticate` header so MCP clients can start the authorization flow.
 * Tokens missing a required scope receive a 403 with an RFC 6750
 * `insufficient_scope` challenge naming the missing scopes, so clients can step
 * up their authorization; a handler can raise the same challenge for scopes only
 * it knows about by throwing `createInsufficientScopeError`.
 *
 * For a resource server that runs separately from the authorization server, or
 * a server using a dynamic `baseURL`, use
 * {@link createMcpProtectedRequestHandler} with explicit verification options
 * instead.
 *
 * @external
 */
export declare const requireMcpAuth: <Auth extends {
  options: BetterAuthOptions;
  $context: Promise<Pick<AuthContext, "baseURL" | "getPlugin"> & DpopReplayAuthContext>;
}>(auth: Auth, handler: (request: Request, accessTokenClaims: JWTPayload) => Awaitable<Response>, opts?: RequireMcpAuthOptions) => (req: Request) => Promise<Response>;
export type { McpOptions, McpProtectedRequestHandlerOptions, RequireMcpAuthOptions };
D:\piaic-mcp\learn-mcp\step-04-auth>type node_modules\@modelcontextprotocol\server\dist\createMcpHandler-DzlXH0KL.d.mts
import { Er as MessageExtraInfo, J as Transport, Tr as MessageClassification, Y as TransportSendOptions, _ as Server, a as McpServer, er as JSONRPCMessage, nr as JSONRPCRequest, tr as JSONRPCNotification, zt as AuthInfo } from "./mcp-BCJHyo7l.mjs";

//#region src/server/perRequestTransport.d.ts

/**
 * How the transport shapes its HTTP response for a request:
 *
 * - `auto` (default): answer with a single JSON body unless the handler emits
 *   a related message before its result, in which case the response upgrades
 *   to an SSE stream.
 * - `sse`: always answer handler output over an SSE stream. The stream opens
 *   once the request has passed the pre-dispatch validation gates, so ladder
 *   rejections keep their mapped HTTP status instead of being framed onto a
 *   200 stream.
 * - `json`: never stream; related messages other than the terminal response
 *   are dropped.
 */
type PerRequestResponseMode = 'auto' | 'sse' | 'json';
/** Constructor options for {@linkcode PerRequestHTTPServerTransport}. */
interface PerRequestHTTPServerTransportOptions {
  /** The edge classification of the message this transport will serve. */
  classification: MessageClassification;
  /** Response shaping for the exchange; defaults to `auto`. */
  responseMode?: PerRequestResponseMode;
  /** SSE keep-alive interval in milliseconds; defaults to `15000`, `0` disables. */
  keepAliveMs?: number;
}
/** Per-exchange context handed to {@linkcode PerRequestHTTPServerTransport.handleMessage}. */
interface PerRequestMessageExtra {
  /**
   * The original HTTP request. Used for handler context and, when the
   * runtime provides an abort signal on it, to cancel the exchange when the
   * client disconnects.
   */
  request?: globalThis.Request;
  /**
   * Validated authentication information supplied by the caller. Strictly
   * pass-through: the transport never populates this from request headers.
   */
  authInfo?: AuthInfo;
}
/**
 * The per-request micro-transport: a real, connected `Transport` whose whole
 * lifetime is one HTTP exchange. See the module documentation for the
 * response shapes it produces.
 *
 * Connecting a `Server` binds the instance to the classified modern revision
 * when its `supportedProtocolVersions` lists it and the SDK implements it.
 */
declare class PerRequestHTTPServerTransport implements Transport {
  onclose?: () => void;
  onerror?: (error: Error) => void;
  onmessage?: <T extends JSONRPCMessage>(message: T, extra?: MessageExtraInfo) => void;
  private readonly _classification;
  private readonly _responseMode;
  private _started;
  private _used;
  private _closed;
  private _terminalDelivered;
  /**
   * `true` only while the inbound message is being delivered synchronously
   * to the connected protocol layer. The pre-handler gates (the era
   * registry gate, the edgeΓåÆinstance handoff check, the missing-handler
   * rejection) answer inside this window; request handlers always run
   * after it (the protocol layer defers them to a microtask). An error
   * sent inside the window is therefore ladder-originated, and an error
   * sent after it is handler-produced.
   */
  private _dispatchWindowOpen;
  private _requestId?;
  private _deferredResponse?;
  private _sse?;
  private _abortCleanup?;
  private readonly _keepAliveMs;
  constructor(options: PerRequestHTTPServerTransportOptions);
  start(): Promise<void>;
  /**
   * Serves the single exchange: delivers the classified message to the
   * connected server instance and resolves with the HTTP response.
   *
   * Throws when called a second time (the transport is strictly
   * single-use), or before a server has been connected to the transport.
   * The returned promise rejects with a connection-closed error when the
   * transport is closed before a response was produced (for example because
   * the client disconnected).
   */
  handleMessage(message: JSONRPCRequest | JSONRPCNotification, extra?: PerRequestMessageExtra): Promise<Response>;
  send(message: JSONRPCMessage, options?: TransportSendOptions): Promise<void>;
  /**
   * Writes an SSE comment frame (a keep-alive heartbeat). Dropped when the
   * exchange is not currently streaming.
   */
  writeCommentFrame(comment: string): void;
  close(): Promise<void>;
  private settleResponse;
  private upgradeToSse;
  private finalizeStream;
  private writeMessageFrame;
  private writeFrame;
}
//#endregion
//#region src/server/serverEventBus.d.ts
/**
 * A change event a server publishes for delivery on open `subscriptions/listen`
 * streams. Each variant maps onto exactly one notification method:
 *
 * - `tools_list_changed` ΓåÆ `notifications/tools/list_changed`
 * - `prompts_list_changed` ΓåÆ `notifications/prompts/list_changed`
 * - `resources_list_changed` ΓåÆ `notifications/resources/list_changed`
 * - `resource_updated` ΓåÆ `notifications/resources/updated` (carries the URI)
 *
 * The bus carries the event and any forwarded notification params ΓÇö the
 * entry's listen router owns subscription-id stamping and per-stream filtering.
 */
type ServerEvent = ({
  kind: 'tools_list_changed';
} | {
  kind: 'prompts_list_changed';
} | {
  kind: 'resources_list_changed';
} | {
  kind: 'resource_updated';
  uri: string;
}) & {
  /** Forwarded notification params; the router stamps its own subscription ID and the event's resource URI. */
  params?: JSONRPCNotification['params'];
};
/**
 * The server-side change-event seam for `subscriptions/listen`.
 *
 * The serving entry (`createMcpHandler`) owns the per-stream listen router:
 * each open `subscriptions/listen` stream registers a listener via
 * `subscribe()`, and consumer code (typically via `handler.notify.*` sugar)
 * publishes change events via `publish()`. In-process servers can use the
 * default {@linkcode InMemoryServerEventBus}; multi-process deployments
 * implement this interface over their own pub/sub.
 *
 * The SDK owns wire semantics (ack-first, filtering, subscription-id
 * stamping, teardown); a `ServerEventBus` only sources the events. It MUST
 * NOT echo back to the listener that published an event when called from
 * inside that listener (no surprise here ΓÇö the default delivers
 * synchronously and listeners never publish).
 */
interface ServerEventBus {
  /**
   * Publish a change event to every registered listener.
   */
  publish(event: ServerEvent): void;
  /**
   * Register a listener; returns an idempotent unsubscribe function.
   */
  subscribe(listener: (event: ServerEvent) => void): () => void;
}
/**
 * A `ServerEventBus` backed by an in-process listener set.
 *
 * `publish()` delivers synchronously to the live listener set (a listener
 * unsubscribing itself mid-dispatch is safe; the entry's listen-router
 * listeners never unsubscribe peers). A throwing listener does not stop
 * delivery to the others.
 */
declare class InMemoryServerEventBus implements ServerEventBus {
  private readonly onerror?;
  private readonly _listeners;
  /**
   * @param onerror - Optional callback for errors thrown by listeners
   *   during dispatch.
   */
  constructor(onerror?: ((error: Error) => void) | undefined);
  publish(event: ServerEvent): void;
  subscribe(listener: (event: ServerEvent) => void): () => void;
  /** The number of currently registered listeners (test/introspection only ΓÇö the routers track capacity via their own open-subscription set). */
  get listenerCount(): number;
}
/**
 * Typed publish-side facade over `bus.publish` returned by `createMcpHandler`:
 * each method publishes the corresponding {@linkcode ServerEvent}. Prefer this
 * over calling `bus.publish` directly ΓÇö the names match the wire methods.
 */
interface ServerNotifier {
  /** Publish `notifications/tools/list_changed` to every open subscription that opted in. */
  toolsChanged(): void;
  /** Publish `notifications/prompts/list_changed` to every open subscription that opted in. */
  promptsChanged(): void;
  /** Publish `notifications/resources/list_changed` to every open subscription that opted in. */
  resourcesChanged(): void;
  /** Publish `notifications/resources/updated` for `uri` to every open subscription that opted in to that URI. */
  resourceUpdated(uri: string): void;
}
//#endregion
//#region src/server/createMcpHandler.d.ts
/**
 * Construction context handed to an {@linkcode McpServerFactory}.
 *
 * Both serving entries call the factory with this context whenever they need
 * a fresh instance: {@linkcode createMcpHandler} once per HTTP request, and
 * `serveStdio` (from `@modelcontextprotocol/server/stdio`) once per
 * connection ΓÇö plus once for a `server/discover` probe instance that is
 * discarded again if the client falls back to `initialize`.
 *
 * Zero-argument factories remain assignable unchanged; the context exists for
 * factories that vary by principal or era (for example multi-tenant servers
 * keyed off `authInfo`, or a factory that registers extra surface only for one
 * era).
 */
interface McpRequestContext {
  /**
   * The protocol era the constructed instance will serve: `modern` for
   * 2026-07-28 (per-request envelope) traffic, `legacy` for 2025-era
   * traffic. Under {@linkcode createMcpHandler} a `legacy` instance serves
   * one request through the stateless legacy fallback (the default ΓÇö
   * `legacy: 'reject'` endpoints are strict and never construct one); under
   * `serveStdio` it serves a connection that opened with the 2025 handshake
   * and stays pinned to that era for its lifetime.
   */
  era: 'legacy' | 'modern';
  /**
   * Validated authentication information passed by the caller of the
   * handler face (pass-through; HTTP only ΓÇö `serveStdio` never sets it).
   */
  authInfo?: AuthInfo;
  /** The original HTTP request being served, when available (HTTP only ΓÇö `serveStdio` never sets it). */
  requestInfo?: Request;
}
/**
 * A factory producing a fresh {@linkcode McpServer} (or low-level
 * {@linkcode Server}) instance for one serving unit: one HTTP request under
 * {@linkcode createMcpHandler}, or one connection (or one discarded
 * `server/discover` probe) under `serveStdio`. The same factory backs every
 * era either entry serves ΓÇö define your tools, resources and prompts once and
 * serve them to both eras.
 */
type McpServerFactory = (ctx: McpRequestContext) => McpServer | Server | Promise<McpServer | Server>;
/** Caller-provided per-request inputs for {@linkcode McpHttpHandler.fetch} and fetch-shaped legacy handlers ({@linkcode LegacyHttpHandler}). */
interface McpHandlerRequestOptions {
  /**
   * Validated authentication information for the request. Strictly
   * pass-through: the handler never populates this from request headers and
   * performs no token verification of its own.
   */
  authInfo?: AuthInfo;
  /** A pre-parsed JSON request body (e.g. `req.body` from `express.json()`). */
  parsedBody?: unknown;
}
/**
 * A fetch-shaped handler serving 2025-era traffic: the shape produced by
 * {@linkcode legacyStatelessFallback}, and the shape a hand-wired composition
 * routes legacy requests to (see {@linkcode isLegacyRequest}). It is not a
 * `legacy` option value ΓÇö the entry's own legacy serving is selected by the
 * `'stateless' | 'reject'` posture only.
 */
type LegacyHttpHandler = (request: Request, options?: McpHandlerRequestOptions) => Promise<Response>;
/** Options for {@linkcode createMcpHandler}. */
interface CreateMcpHandlerOptions {
  /**
   * How 2025-era (non-envelope) traffic is served:
   *
   * - `'stateless'` (the default, also when the option is omitted) ΓÇö
   *   old-school stateless serving: each legacy request is answered by a
   *   fresh instance from the same factory over a streamable HTTP transport
   *   constructed with only `sessionIdGenerator: undefined` (the established
   *   stateless idiom). Because serving is per-request and stateless, GET and
   *   DELETE (2025 session operations) are answered with `405` /
   *   `Method not allowed.`.
   * - `'reject'` ΓÇö modern-only strict: legacy-classified requests are
   *   rejected with the unsupported-protocol-version error naming the
   *   endpoint's supported revisions (legacy-classified notifications are
   *   acknowledged with `202` and dropped). **There is no 2025 serving in
   *   this mode.**
   *
   * There is no handler-valued option: to keep an existing legacy deployment
   * (for example a sessionful streamable HTTP wiring) serving 2025 traffic
   * next to this entry, route in user land with {@linkcode isLegacyRequest}
   * in front of a `legacy: 'reject'` handler ΓÇö see that predicate's
   * documentation for the pattern.
   */
  legacy?: 'stateless' | 'reject';
  /** Callback for out-of-band errors and rejected requests (reporting only; it never alters the response). */
  onerror?: (error: Error) => void;
  /**
   * Response shaping for modern (2026-07-28) request exchanges:
   *
   * - `'auto'` (default) ΓÇö a single JSON body unless the handler emits a
   *   related message before its result, in which case the response upgrades
   *   to an SSE stream.
   * - `'sse'` ΓÇö always stream.
   * - `'json'` ΓÇö never stream. **Mid-call notifications (progress, logging,
   *   any related message emitted before the result) are dropped** ΓÇö only the
   *   terminal result is delivered. Listen-class subscription streams are
   *   always served over SSE regardless of this setting.
   */
  responseMode?: PerRequestResponseMode;
  /**
   * The change-event bus `subscriptions/listen` streams subscribe to.
   *
   * When omitted, an in-process {@link InMemoryServerEventBus} is created
   * and the returned handler's `notify` sugar publishes onto it.
   * Multi-process deployments supply their own implementation over their
   * pub/sub backend; the same instance can be shared across handlers.
   */
  bus?: ServerEventBus;
  /**
   * Reject a new `subscriptions/listen` with `-32603` 'Subscription limit
   * reached' (in-band, HTTP 200, before the ack) when this many subscription
   * streams are already open on this handler.
   * @default 1024
   */
  maxSubscriptions?: number;
  /**
   * SSE comment-frame keepalive interval for every SSE stream this handler
   * serves. In modern `auto` mode it starts after SSE upgrade. Set to `0` to disable.
   * @default 15000
   */
  keepAliveMs?: number;
  /**
   * Upper bound, in bytes, on a POST body the handler reads itself (the
   * classification step and the stateless legacy leg). A body over the bound
   * is answered `413` before anything is parsed or any server instance is
   * created. Not applied to a body supplied as `parsedBody`. Must be a
   * positive number. Hand-wired compositions routing on
   * {@linkcode isLegacyRequest} pass the same value to the predicate.
   * @default 4194304 (4 MiB)
   */
  maxRequestBodySize?: number;
}
/**
 * The handler returned by {@linkcode createMcpHandler}: a web-standard
 * `{ fetch, close, notify, bus }` object ΓÇö the shape Workers/Bun/Deno expect
 * from `export default`. `fetch` is an arrow-assigned bound property: it can be
 * detached and passed around (`const { fetch } = handler`) without losing its
 * binding.
 *
 * Node frameworks (Express, Fastify, plain `node:http`) wrap the handler once
 * with `toNodeHandler(handler)` from `@modelcontextprotocol/node`.
 */
interface McpHttpHandler {
  /** Web-standard face: serve one HTTP request and resolve with the response. */
  fetch: (request: Request, options?: McpHandlerRequestOptions) => Promise<Response>;
  /**
   * Tears down the modern leg: aborts in-flight modern exchanges and closes
   * their per-request instances. Legacy serving is unaffected ΓÇö the
   * stateless fallback is per-request by construction and holds nothing
   * between exchanges.
   */
  close: () => Promise<void>;
  /**
   * Typed publish-side facade over the handler's `subscriptions/listen` bus:
   * each method publishes the corresponding change event to every open
   * subscription stream that opted in to that notification type.
   *
   * Safe to call when no subscription is open (no-op).
   */
  notify: ServerNotifier;
  /**
   * The change-event bus this handler's `subscriptions/listen` streams
   * subscribe to (the supplied `bus` option, or the auto-created in-process
   * default).
   */
  bus: ServerEventBus;
}
/** Options for {@linkcode legacyStatelessFallback}. */
interface LegacyStatelessFallbackOptions {
  /**
   * Upper bound, in bytes, on a POST body the leg reads itself (not applied
   * to a body supplied as `parsedBody`). Must be a positive number.
   * @default 4194304 (4 MiB)
   */
  maxRequestBodySize?: number;
}
declare function legacyStatelessFallback(factory: McpServerFactory, onerror?: (error: Error) => void, options?: LegacyStatelessFallbackOptions): LegacyHttpHandler;
/** Options for {@linkcode isLegacyRequest}. */
interface IsLegacyRequestOptions {
  /**
   * The same `maxRequestBodySize` the handler the predicate routes for was
   * created with, so the two read the body under one bound (a body over it
   * classifies `false`; the modern handler answers `413`).
   * @default 4194304 (4 MiB)
   */
  maxRequestBodySize?: number;
}
/**
 * Whether {@linkcode createMcpHandler} would route this request to its legacy
 * (2025-era) serving rather than the modern (2026-07-28) path.
 *
 * Call it with just the request: `await isLegacyRequest(request)`. For a
 * `POST` the body is read from an internal clone, so the request you pass
 * stays fully readable for whichever handler you route it to ΓÇö no second
 * argument is needed. (In a Node `(req, res)` handler, build that `Request`
 * with `toWebRequest(req)` from `@modelcontextprotocol/node`; behind a body
 * parser, which has already drained the Node stream, build it as
 * `toWebRequest(req, req.body)` so the bytes come from the parsed body ΓÇö
 * either way the predicate still takes just the request.) The optional
 * `parsedBody` is a perf escape hatch for a body you already hold parsed:
 * pass it and the predicate classifies from the value directly, reading and
 * cloning nothing. It is needed, not just faster, when the request's own
 * body was already read ΓÇö the internal clone is then impossible (cloning a
 * used body throws a `TypeError`), so such a single-argument call rejects
 * instead of guessing.
 *
 * This is the entry's own classification step exported as a predicate ΓÇö it
 * runs exactly the code `createMcpHandler` runs to make the routing decision,
 * not a re-implementation ΓÇö so a hand-wired composition that branches on it
 * can never disagree with the entry. It is classification only: hand-wired
 * compositions must validate Content-Type themselves (415 for POSTs whose
 * media type is not `application/json`, via {@linkcode isJsonContentType})
 * before dispatching either leg ΓÇö routing the legacy leg into the SDK
 * transports gets their built-in check, but a custom modern leg has none. Use it to keep an existing legacy
 * deployment (for example a sessionful streamable HTTP wiring) serving 2025
 * traffic next to a strict modern endpoint, now that the entry has no
 * handler-valued `legacy` option:
 *
 * ```ts
 * import { createMcpHandler, isLegacyRequest } from '@modelcontextprotocol/server';
 *
 * const modern = createMcpHandler(factory, { legacy: 'reject' });
 *
 * export default {
 *     async fetch(request: Request): Promise<Response> {
 *         if (await isLegacyRequest(request)) {
 *             // e.g. an existing sessionful WebStandardStreamableHTTPServerTransport wiring
 *             return myExistingLegacyHandler(request);
 *         }
 *         return modern.fetch(request);
 *     }
 * };
 * ```
 *
 * Semantics (identical to the entry's routing):
 *
 * - Returns `true` only for requests with no per-request `_meta` envelope
 *   claim: claim-less POSTs (including the `initialize` handshake and 2025-era
 *   notification POSTs without a modern protocol-version header), body-less
 *   GET/DELETE session operations, all-legacy JSON-RPC batch arrays, posted
 *   JSON-RPC responses, and POSTs whose body is empty or not valid JSON.
 * - Returns `false` for everything the modern path answers, including its
 *   validation-ladder rejections: a request carrying the envelope claim (even
 *   one naming a revision the endpoint does not serve ΓÇö the modern path
 *   answers it with the unsupported-protocol-version error), a malformed
 *   envelope behind a present claim (answered `-32602`), a request whose
 *   `MCP-Protocol-Version` header names a modern revision but that lacks the
 *   envelope (`-32602`), header/body mismatches (`-32020`), and a POST body
 *   over the size limit (413). Consumers
 *   routing on the predicate must send `false` traffic to the modern handler,
 *   never to a legacy handler ΓÇö the modern path owns those error answers.
 * - `server/discover` probes sent by negotiating clients always carry the
 *   envelope claim, so they are never legacy; a hand-built claim-less POST to
 *   a method named `server/discover` has no claim and classifies legacy,
 *   exactly as the entry itself routes it.
 */
declare function isLegacyRequest(request: Request, parsedBody?: unknown, options?: IsLegacyRequestOptions): Promise<boolean>;
/**
 * Creates an HTTP handler that serves the 2026-07-28 protocol revision from a
 * per-request server factory and, by default, falls back to old-school
 * stateless serving for 2025-era traffic. Pass `legacy: 'reject'` for a
 * modern-only strict endpoint.
 *
 * Mounting: `handler.fetch` is the web-standard face (Cloudflare Workers,
 * Deno, Bun, Hono's `c.req.raw`); for Express/Fastify/plain `node:http`, wrap
 * the handler once with `toNodeHandler(handler)` from
 * `@modelcontextprotocol/node`. When mounting bare on a fetch-native runtime,
 * put Origin/Host validation in front of the handler ΓÇö the entry itself is
 * deliberately validation-free:
 *
 * ```ts
 * import { hostHeaderValidationResponse, originValidationResponse, localhostAllowedHostnames, localhostAllowedOrigins } from '@modelcontextprotocol/server';
 *
 * export default {
 *     async fetch(request: Request): Promise<Response> {
 *         const rejected =
 *             hostHeaderValidationResponse(request, localhostAllowedHostnames()) ??
 *             originValidationResponse(request, localhostAllowedOrigins());
 *         return rejected ?? handler.fetch(request);
 *     }
 * };
 * ```
 *
 * Use ONE factory for both legs: the same tools/resources/prompts definition
 * backs the modern path and the stateless legacy fallback, so the two eras can
 * never drift apart. To keep an existing legacy deployment (for example a
 * sessionful streamable HTTP wiring) serving 2025 traffic instead of the
 * stateless fallback, route in user land with {@linkcode isLegacyRequest} in
 * front of a strict handler ΓÇö see that predicate's documentation for the
 * pattern. Power users composing transport-neutral routing can also use the
 * exported building blocks directly: {@linkcode classifyInboundRequest} for
 * the era decision and `PerRequestHTTPServerTransport` for single-exchange
 * serving ΓÇö such compositions must reject POSTs whose Content-Type media type
 * is not `application/json` (415) before parsing the body, using
 * {@linkcode isJsonContentType}; neither building block performs this
 * validation itself.
 *
 * The entry performs no token verification: `authInfo` given to `fetch` is
 * passed through to handlers and the factory as-is and is never derived from
 * request headers.
 */
declare function createMcpHandler(factory: McpServerFactory, options?: CreateMcpHandlerOptions): McpHttpHandler;
//#endregion
export { PerRequestHTTPServerTransportOptions as _, McpHandlerRequestOptions as a, McpServerFactory as c, legacyStatelessFallback as d, InMemoryServerEventBus as f, PerRequestHTTPServerTransport as g, ServerNotifier as h, LegacyStatelessFallbackOptions as i, createMcpHandler as l, ServerEventBus as m, IsLegacyRequestOptions as n, McpHttpHandler as o, ServerEvent as p, LegacyHttpHandler as r, McpRequestContext as s, CreateMcpHandlerOptions as t, isLegacyRequest as u, PerRequestMessageExtra as v, PerRequestResponseMode as y };
//# sourceMappingURL=createMcpHandler-DzlXH0KL.d.mts.map
D:\piaic-mcp\learn-mcp\step-04-auth>
