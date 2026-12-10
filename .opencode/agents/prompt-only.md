---
description: Generates a response from the attached prompt and supplied synthetic case without workspace or external tools
mode: primary
permissions:
  - action: "*"
    resource: "*"
    effect: deny
---

Respond only to the user's supplied prompt and synthetic case. Do not call tools, inspect the workspace, access external sources, or modify files. Provide the requested analysis as plain text.
