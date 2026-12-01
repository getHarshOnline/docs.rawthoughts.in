---
title: "Interface: AnalyticsConfiguration"
---

<a id="interface&#45;analyticsconfiguration"></a>

## Properties {#properties}

### campaign? {#campaign}

> `optional` **campaign?**: \{ `content`: `string`; `medium`: `string`; `name`: `string`; `source`: `string`; \}

Fixed public campaign labels selected from the publication's declared links\.

#### content {#gazette-anchor-content}

> **content**: `string`

#### medium {#medium}

> **medium**: `string`

#### name {#name}

> **name**: `string`

#### source {#source}

> **source**: `string`

-----

### loadTimeoutMs? {#loadtimeoutms}

> `optional` **loadTimeoutMs?**: `number`

Positive tag\-load timeout, at most 30000 milliseconds; default 10000\.

-----

### maxEvents? {#maxevents}

> `optional` **maxEvents?**: `number`

Positive module\-submitted event ceiling, at most 1000; default 1000\.

-----

### measurementId {#measurementid}

> **measurementId**: `string`

Exact explicit GA4 G\- ID, at most 64 ASCII characters; not account/property certification\.

-----

### publicPageUrl {#publicpageurl}

> **publicPageUrl**: `string`

Exact resolved canonical public HTTP\(S\) URL, without credentials/query/fragment\.
