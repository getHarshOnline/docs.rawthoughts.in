---
title: "Type Alias: AnalyticsEventArguments"
---

<a id="type&#45;alias&#45;analyticseventarguments"></a>

> **AnalyticsEventArguments** \= \[`name`: [`PageEvent`](/gazette/javascript/analytics/type-aliases/PageEvent), `coordinates`: [`AnalyticsCoordinates`](/gazette/javascript/analytics/interfaces/AnalyticsCoordinates) \& \{ `percent?`: `never`; `video?`: `never`; \}\] \| \[`name`: `"read_depth"`, `coordinates`: [`AnalyticsCoordinates`](/gazette/javascript/analytics/interfaces/AnalyticsCoordinates) \& \{ `percent`: [`VideoMilestone`](/gazette/javascript/analytics/type-aliases/VideoMilestone) \| `100`; `video?`: `never`; \}\] \| \[`name`: `"video_open"` \| `"video_start"` \| `"video_complete"`, `coordinates`: [`AnalyticsCoordinates`](/gazette/javascript/analytics/interfaces/AnalyticsCoordinates) \& \{ `percent?`: `never`; `video`: `string`; \}\] \| \[`name`: `"video_progress"`, `coordinates`: [`AnalyticsCoordinates`](/gazette/javascript/analytics/interfaces/AnalyticsCoordinates) \& \{ `percent`: [`VideoMilestone`](/gazette/javascript/analytics/type-aliases/VideoMilestone); `video`: `string`; \}\]
