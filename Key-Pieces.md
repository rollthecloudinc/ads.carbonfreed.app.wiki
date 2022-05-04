# Hosting

Hosted from a CDN as a completely static site.

# Pre-rendering

Angular site pre-rendered to static pages. Panel pages pre-rendered as static pages in background process when saved and uploaded to CDN replacing any existing page. Cache invalidated for page.

blocker:
* Build e2e panel page pre-render and upload workflow.
* add s3 and open search proxy to verti-go.