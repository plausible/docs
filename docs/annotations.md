---
title: Annotations
description: "Add annotations to mark important events directly on your Plausible traffic chart. Deployments, campaigns, outages: see the context behind every spike or drop."
---

import useBaseUrl from '@docusaurus/useBaseUrl';

Annotations let you pin notes to specific dates directly on your traffic chart. A product launch, a campaign going live, a site outage, a big press mention: anything that might explain a change in your data.

When you spot a spike or a drop, annotations tell you why it happened. The context is right there on the chart.

## Personal and team annotations

There are two types of annotations:

- **Personal notes** are visible only to you. Use these for notes that are relevant to your own workflow but not worth surfacing to the whole team.
- **Site notes** are visible to all team members who have access to the dashboard, as well as anyone viewing through a [shared link](shared-links.md).

## Where annotations appear

Annotations show up as markers along the bottom of the main traffic chart. When the date of an annotation falls within your selected time range, the marker appears on the chart. Hover over a marker to read the note attached to it.

<div class="browser screenshot-padded">
<img alt="Annotation shown in the tooltip on the Plausible traffic chart, with a marker below the date" src={useBaseUrl('img/plausible-annotations-traffic-chart.webp')} width="1104" height="544" loading="lazy" decoding="async" />
</div>

## Add an annotation

Hover over the date on the chart where you want to place the annotation. Right-click to pin the tooltip for that date and select **Add note**. Write a short note describing the event and choose whether it should be personal or shared with your team. Save it and the annotation will appear on the chart immediately.

## Edit or delete an annotation

Hover over the date on the chart where an annotation exists. Right-click to pin the notes for that date, then click the pencil icon next to the note. Edit the note and save it, or click **Delete note** to remove the annotation entirely. You can always edit or delete your personal annotations. Only team members with editor access or above can add, edit or delete site annotations.

<div class="browser screenshot-padded">
<img alt="Pinned tooltip on the Plausible traffic chart with a pencil icon to edit or delete the note" src={useBaseUrl('img/plausible-annotations-edit-note.webp')} width="1104" height="492" loading="lazy" decoding="async" />
</div>

## Limits

Each site can have up to 500 annotations. Personal notes and site notes from all team members count towards the same limit. Each note can be up to 250 characters long. 

## Practical uses

Annotations are most useful when your team is making changes that affect traffic. Some common things worth marking:

- **Deployments:** a significant change to the site that might affect page speed, structure or conversion rate
- **Marketing campaigns:** when a paid campaign, newsletter or social post goes live
- **SEO changes:** publishing new content, updating meta data or restructuring URLs
- **Technical incidents:** a downtime period, a tracking issue or a misconfigured redirect
- **External coverage:** a press mention, a viral post or a spike from an unexpected source
- **A/B tests:** start and end dates for experiments that affect traffic or conversion behavior ([how to measure A/B tests](ab-testing.md))

Annotating these events means future you (and your teammates) can read the chart without having to dig through Slack, commit history or email threads to understand what changed.

:::tip
Annotate events as they happen rather than after the fact. A note added on the day of a deployment is more useful than one added a week later when you're trying to explain a traffic change.
:::
