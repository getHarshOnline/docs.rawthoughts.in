---
title: "Interface: AnalyticsController"
---

<a id="interface&#45;analyticscontroller"></a>

## Methods {#methods}

### event\(\) {#event}

> **event**\(\.\.\.`args`: \[`name`: [`PageEvent`](/gazette/javascript/analytics/type-aliases/PageEvent), `coordinates`: [`AnalyticsCoordinates`](/gazette/javascript/analytics/interfaces/AnalyticsCoordinates) \& \{ `percent?`: `undefined`; `video?`: `undefined`; \}, `transport?`: \{ `onProcessed`: \(\) \=\> `void`; \}\] \| \[`name`: `"intake_start"`, `coordinates`: [`AnalyticsCoordinates`](/gazette/javascript/analytics/interfaces/AnalyticsCoordinates) \& [`IntakeOrigin`](/gazette/javascript/analytics/type-aliases/IntakeOrigin), `transport?`: \{ `onProcessed`: \(\) \=\> `void`; \}\] \| \[`name`: `"link_open"`, `coordinates`: [`AnalyticsCoordinates`](/gazette/javascript/analytics/interfaces/AnalyticsCoordinates) \& \{ `button`: `string`; `destination_host?`: `string`; \}, `transport?`: \{ `onProcessed`: \(\) \=\> `void`; \}\] \| \[`name`: `"read_depth"`, `coordinates`: [`AnalyticsCoordinates`](/gazette/javascript/analytics/interfaces/AnalyticsCoordinates) \& \{ `percent`: [`VideoMilestone`](/gazette/javascript/analytics/type-aliases/VideoMilestone) \| `100`; `video?`: `undefined`; \}, `transport?`: \{ `onProcessed`: \(\) \=\> `void`; \}\] \| \[`name`: `"video_open"` \| `"video_start"` \| `"video_complete"`, `coordinates`: [`AnalyticsCoordinates`](/gazette/javascript/analytics/interfaces/AnalyticsCoordinates) \& \{ `percent?`: `undefined`; `video`: `string`; \}, `transport?`: \{ `onProcessed`: \(\) \=\> `void`; \}\] \| \[`name`: `"video_progress"`, `coordinates`: [`AnalyticsCoordinates`](/gazette/javascript/analytics/interfaces/AnalyticsCoordinates) \& \{ `percent`: [`VideoMilestone`](/gazette/javascript/analytics/type-aliases/VideoMilestone); `video`: `string`; \}, `transport?`: \{ `onProcessed`: \(\) \=\> `void`; \}\]\): [`AnalyticsSubmission`](/gazette/javascript/analytics/type-aliases/AnalyticsSubmission)

onProcessed observes Google tag command completion\. The callback timeout is 500 ms\.

#### Parameters {#parameters}

<Heading level={5} id="args" className="scroll-mt-(--scroll-mt)">args</Heading>

\[`name`: [`PageEvent`](/gazette/javascript/analytics/type-aliases/PageEvent), `coordinates`: [`AnalyticsCoordinates`](/gazette/javascript/analytics/interfaces/AnalyticsCoordinates) \& \{ `percent?`: `undefined`; `video?`: `undefined`; \}, `transport?`: \{ `onProcessed`: \(\) \=\> `void`; \}\] \| \[`name`: `"intake_start"`, `coordinates`: [`AnalyticsCoordinates`](/gazette/javascript/analytics/interfaces/AnalyticsCoordinates) \& [`IntakeOrigin`](/gazette/javascript/analytics/type-aliases/IntakeOrigin), `transport?`: \{ `onProcessed`: \(\) \=\> `void`; \}\] \| \[`name`: `"link_open"`, `coordinates`: [`AnalyticsCoordinates`](/gazette/javascript/analytics/interfaces/AnalyticsCoordinates) \& \{ `button`: `string`; `destination_host?`: `string`; \}, `transport?`: \{ `onProcessed`: \(\) \=\> `void`; \}\] \| \[`name`: `"read_depth"`, `coordinates`: [`AnalyticsCoordinates`](/gazette/javascript/analytics/interfaces/AnalyticsCoordinates) \& \{ `percent`: [`VideoMilestone`](/gazette/javascript/analytics/type-aliases/VideoMilestone) \| `100`; `video?`: `undefined`; \}, `transport?`: \{ `onProcessed`: \(\) \=\> `void`; \}\] \| \[`name`: `"video_open"` \| `"video_start"` \| `"video_complete"`, `coordinates`: [`AnalyticsCoordinates`](/gazette/javascript/analytics/interfaces/AnalyticsCoordinates) \& \{ `percent?`: `undefined`; `video`: `string`; \}, `transport?`: \{ `onProcessed`: \(\) \=\> `void`; \}\] \| \[`name`: `"video_progress"`, `coordinates`: [`AnalyticsCoordinates`](/gazette/javascript/analytics/interfaces/AnalyticsCoordinates) \& \{ `percent`: [`VideoMilestone`](/gazette/javascript/analytics/type-aliases/VideoMilestone); `video`: `string`; \}, `transport?`: \{ `onProcessed`: \(\) \=\> `void`; \}\]

#### Returns {#returns}

[`AnalyticsSubmission`](/gazette/javascript/analytics/type-aliases/AnalyticsSubmission)

-----

### grant\(\) {#grant}

> **grant**\(`stillAllowed?`: \(\) \=\> `boolean`\): `Promise`\<[`AnalyticsStatus`](/gazette/javascript/analytics/interfaces/AnalyticsStatus)\>

The Theme may recheck consent before the request and before configuring the loaded tag\.

#### Parameters {#parameters-1}

<Heading level={5} id="stillallowed" className="scroll-mt-(--scroll-mt)">stillAllowed?</Heading>

\(\) \=\> `boolean`

#### Returns {#returns-1}

`Promise`\<[`AnalyticsStatus`](/gazette/javascript/analytics/interfaces/AnalyticsStatus)\>

-----

### status\(\) {#status}

> **status**\(\): [`AnalyticsStatus`](/gazette/javascript/analytics/interfaces/AnalyticsStatus)

#### Returns {#returns-2}

[`AnalyticsStatus`](/gazette/javascript/analytics/interfaces/AnalyticsStatus)

-----

### withdraw\(\) {#withdraw}

> **withdraw**\(\): [`AnalyticsStatus`](/gazette/javascript/analytics/interfaces/AnalyticsStatus)

Terminal for this document; a later grant refuses with analytics\_new\_document\_required\.

#### Returns {#returns-3}

[`AnalyticsStatus`](/gazette/javascript/analytics/interfaces/AnalyticsStatus)
