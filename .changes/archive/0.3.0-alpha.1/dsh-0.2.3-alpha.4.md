---
category: Changed
---
- The declared DSH host surface moves to 0.2.3-alpha.4: `engines.dsh` accepts `^0.2.3-alpha.4`, the React peer moves to `^19.3.1`, and the README badges name the same versions. The two supervision routes now state `auth: 'required'`, matching the host's authenticated-by-default route policy; the browser half reaches them same-origin, so signed-in sessions keep working. No other host seam changed.
