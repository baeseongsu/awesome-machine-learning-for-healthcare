# Contributing

Thank you for helping maintain this curated bibliography. Keep additions
focused on machine learning research with a clear healthcare application and
follow the curation rules below.

## Paper year

Assign a paper to the year of its earliest verifiable public research version,
such as its first arXiv submission, conference proceedings publication, or
online journal publication. A later venue publication does not move the paper
to a new year group.

When the earliest year is unclear, use the earliest date shown by a canonical
paper page or bibliographic record. Do not infer a year from an identifier
alone. Keep the canonical venue and its publication year in the citation.

## Year groups

The README uses a rolling three-year window. For calendar year `Y`, keep
separate groups for `Y - 2`, `Y - 1`, and `Y`, and consolidate all earlier
papers under `Through Y - 3`. Omit groups that contain no papers.

Use HTML comments to mark year groups in the README source. Put each marker
on its own line directly above the first paper in the group. Indent the
marker by two spaces and leave no blank line between groups so each topic
renders as one continuous list. Keep publication years visible in citations.

The 2027 window uses these markers.

```markdown
  <!-- Through 2024 -->
  <!-- 2025 -->
  <!-- 2026 -->
  <!-- 2027 -->
```

At the first maintenance update each calendar year, move the oldest separate
year into the `Through` group. Add the new year's group in each section when
its first paper is listed.

## Entry format

Place each paper under the most specific relevant topic and use the existing
README format:

```text
- [Paper title](canonical-paper-url) | Venue, year | [Code](repository-url)
```

The code link is optional. Preserve the order of existing entries unless a
separate curation change explicitly calls for reordering.
