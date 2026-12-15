## 🧑‍💻 About Me

Building and maintaining **[Obyflow](https://github.com/Obyflow/obyflow)** — a local-first observability platform for debugging LLM, RAG, and agent systems.

Focused on evidence-first root-cause investigation across traces, failures, and AI workflows.

<br>

## 🌱 Selected Open Source Contributions

<table>
<td width="50%" valign="top">

<div align="center">

[![Google ADK](https://img.shields.io/badge/Google%20ADK-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://github.com/google/adk-java)
[![Merged PR](https://img.shields.io/badge/Merged%20PRS-8957e5?style=for-the-badge&logo=git&logoColor=white)](https://github.com/google/adk-java/pulls?q=is%3Apr+author%3AAnupamKumar-1)

</div>

- [adk-js](https://github.com/google/adk-js) - Fixed Cloud SQL Unix-socket connections for MySQL, MariaDB and Postgres, merged to `main` [PR #871](https://github.com/google/adk-js/pull/871) and released in [v2.1.0](https://github.com/google/adk-js/releases/tag/main-v2.1.0) ([3b59a2c](https://github.com/google/adk-js/commit/3b59a2c0b361e229ee3b8c26e93588fb512773db))
- [adk-java](https://github.com/google/adk-java) - Fixed **`ChatCompletionsHttpClient`** to expose non-success HTTP status via a typed exception instead of a plain `IOException`, merged to `main` [PR #1452](https://github.com/google/adk-java/pull/1452) and released in [v1.9.0](https://github.com/google/adk-java/releases/tag/v1.9.0) ([052f31a](https://github.com/google/adk-java/commit/052f31ad3799124a36bb3bb732458d748fcc6586))
- [adk-java](https://github.com/google/adk-java) - Fixed Vertex AI session response handling to validate HTTP status before parsing the response, preventing non-success responses from being parsed as valid session data, merged to `main` [PR #1467](https://github.com/google/adk-java/pull/1467) and released in [v1.10.0](https://github.com/google/adk-java/releases/tag/v1.10.0) ([4192aca](https://github.com/google/adk-java/commit/4192aca586bf0bd47f3fa14bbd7d5959d3c07fdb))
<div align="center">

[![Swiftlang](https://img.shields.io/badge/Swiftlang-FA7343?style=for-the-badge&logo=swift&logoColor=white)](https://github.com/swiftlang)
[![Merged PR](https://img.shields.io/badge/Merged%20PRS-8957e5?style=for-the-badge&logo=git&logoColor=white)](https://github.com/swiftlang)

</div>

- [llvm-project](https://github.com/swiftlang/llvm-project) - Migrated Sema call sites to use `Type::isSinglePointerType()` instead of reading the ptrattr directly off `PointerType`, consolidating pointer-singleness checks under BoundsSafety — [PR #13846](https://github.com/swiftlang/llvm-project/pull/13846)
- [swift-build](https://github.com/swiftlang/swift-build) - Fixed a **Build Server Protocol (BSP)** issue — corrected transposed `indexStorePath` / `indexDatabasePath` values in the `build/initialize` response, improving BSP client compatibility — [PR #1576](https://github.com/swiftlang/swift-build/pull/1576)

<div align="center">

[![Meshery](https://img.shields.io/badge/Meshery-00B39F?style=for-the-badge&logo=data:image%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyBpZD0iTGF5ZXJfMSIgZGF0YS1uYW1lPSJMYXllciAxIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyMDcuNDYgMjA3LjU3Ij48ZGVmcz48c3R5bGU%2BLmNscy0xLCAuY2xzLTIge2ZpbGw6ICNmZmY7fS5jbHMtMyB7ZmlsbDogI2UyZTJlMjt9LmNscy0yIHtvcGFjaXR5OiAuODt9PC9zdHlsZT48L2RlZnM%2BPHBvbHlnb24gY2xhc3M9ImNscy0xIiBwb2ludHM9IjEwNi44MyA0OC45MiAxMDYuODMgOTguNDkgMTQ5Ljc5IDczLjYyIDEwNi44MyA0OC45MiIvPjxwb2x5Z29uIGNsYXNzPSJjbHMtMSIgcG9pbnRzPSIxMDYuODMgMTA4Ljg2IDEwNi44MyAxNTguNjcgMTUwLjE5IDEzMy44OCAxMDYuODMgMTA4Ljg2Ii8%2BPHBvbHlnb24gY2xhc3M9ImNscy0yIiBwb2ludHM9IjEwMC42NCA5OC4xNSAxMDAuNjQgNDkuMzQgNTguMjEgNzMuNjYgMTAwLjY0IDk4LjE1Ii8%2BPHBhdGggY2xhc3M9ImNscy0yIiBkPSJtMTUuNTMsMTU4LjVjOC4zMiwxMy4zOCwxOS41OSwyNC43MiwzMi45MiwzMy4xMnYtNTIuMThsLTMyLjkyLDE5LjA2WiIvPjxwb2x5Z29uIGNsYXNzPSJjbHMtMiIgcG9pbnRzPSIxMDAuNjQgMTU4LjQ0IDEwMC42NCAxMDkuMjIgNTguMTEgMTMzLjg1IDEwMC42NCAxNTguNDQiLz48cG9seWdvbiBjbGFzcz0iY2xzLTEiIHBvaW50cz0iNTQuNjMgMTg4LjUyIDk3LjcxIDE2My44OSA1NC42MyAxMzguOTggNTQuNjMgMTg4LjUyIi8%2BPHBvbHlnb24gY2xhc3M9ImNscy0yIiBwb2ludHM9IjE1My4xMyAxODguNzggMTUzLjEzIDEzOS4zMiAxMTAuMTIgMTYzLjkyIDE1My4xMyAxODguNzgiLz48cGF0aCBjbGFzcz0iY2xzLTIiIGQ9Im0xOTUuMjcsMTUyLjc1YzcuMTYtMTMuMzUsMTEuNDgtMjguNDQsMTIuMTctNDQuNDhsLTQ0Ljg0LDI1LjY0LDMyLjY3LDE4Ljg1WiIvPjxwb2x5Z29uIGNsYXNzPSJjbHMtMSIgcG9pbnRzPSIxNTkuMzIgMTI4LjY2IDIwMi41NSAxMDMuOTQgMTU5LjMyIDc5LjA5IDE1OS4zMiAxMjguNjYiLz48cG9seWdvbiBjbGFzcz0iY2xzLTIiIHBvaW50cz0iMTUzLjEzIDY4LjQgMTUzLjEzIDE5LjI1IDExMC4zMiA0My43OSAxNTMuMTMgNjguNCIvPjxwb2x5Z29uIGNsYXNzPSJjbHMtMiIgcG9pbnRzPSIxNTMuMTMgMTI4LjQ0IDE1My4xMyA3OC44MyAxMTAuMjIgMTAzLjY4IDE1My4xMyAxMjguNDQiLz48cG9seWdvbiBjbGFzcz0iY2xzLTMiIHBvaW50cz0iMTAzLjc0IDIwNy41NyAxMDMuNzQgMjA3LjU3IDEwMy43MyAyMDcuNTcgMTAzLjc0IDIwNy41NyIvPjxwb2x5Z29uIGNsYXNzPSJjbHMtMSIgcG9pbnRzPSI1NC42MyA3OC43NCA1NC42MyAxMjguNzEgOTcuODYgMTAzLjY4IDU0LjYzIDc4Ljc0Ii8%2BPHBhdGggY2xhc3M9ImNscy0yIiBkPSJtMTAwLjY0LDBjLTE2LjQzLjQ4LTMxLjksNC43OC00NS41NiwxMi4wNGw0NS41NiwyNi4xOVYwWiIvPjxwb2x5Z29uIGNsYXNzPSJjbHMtMSIgcG9pbnRzPSI1NC42MyAxOC45MSA1NC42MyA2OC41OCA5Ny44OSA0My43OCA1NC42MyAxOC45MSIvPjxwYXRoIGNsYXNzPSJjbHMtMiIgZD0ibTQ4LjQ0LDE1Ljg5Yy0xMy4zMyw4LjQtMjQuNiwxOS43NS0zMi45MiwzMy4xNGwzMi45MiwxOVYxNS44OVoiLz48cGF0aCBjbGFzcz0iY2xzLTEiIGQ9Im0xNTIuODUsMTIuMjhDMTM5LjA4LDQuODgsMTIzLjQ0LjQ5LDEwNi44MywwdjM4LjY2bDQ2LjAyLTI2LjM4WiIvPjxwYXRoIGNsYXNzPSJjbHMtMSIgZD0ibTAsMTA3LjRjLjU3LDE2LjUyLDQuOTksMzIuMDYsMTIuNDEsNDUuNzVsMzMuMzQtMTkuM0wwLDEwNy40WiIvPjxwYXRoIGNsYXNzPSJjbHMtMSIgZD0ibTEyLjQxLDU0LjM3QzUuMDMsNjgsLjYxLDgzLjQ2LDAsOTkuOWw0NS43OS0yNi4yNUwxMi40MSw1NC4zN1oiLz48cGF0aCBjbGFzcz0iY2xzLTIiIGQ9Im01NSwxOTUuNDNjMTMuNjgsNy4yOSwyOS4xOCwxMS42LDQ1LjY0LDEyLjA5di0zOC4xOGwtNDUuNjQsMjYuMVoiLz48cGF0aCBjbGFzcz0iY2xzLTEiIGQ9Im0xOTIuMDQsNDkuMTZjLTguMjctMTMuMzQtMTkuNDctMjQuNjgtMzIuNzItMzMuMDl2NTIuMDNsMzIuNzItMTguOTRaIi8%2BPHBhdGggY2xhc3M9ImNscy0xIiBkPSJtMTU5LjMyLDE5MS40NGMxMy4zMi04LjQ2LDI0LjU5LTE5Ljg4LDMyLjg3LTMzLjMzbC0zMi44Ny0xOC45N3Y1Mi4yOVoiLz48cGF0aCBjbGFzcz0iY2xzLTIiIGQ9Im0yMDcuNDYsOTkuNjNjLS42NC0xNi4yOC01LjAyLTMxLjYtMTIuMzItNDUuMTJsLTMyLjk3LDE5LjA5LDQ1LjI4LDI2LjAzWiIvPjxwYXRoIGNsYXNzPSJjbHMtMSIgZD0ibTEwNi44MywyMDcuNTJjMTYuNDItLjQ4LDMxLjg5LTQuNzgsNDUuNTQtMTIuMDNsLTQ1LjU0LTI2LjMzdjM4LjM2WiIvPjxwb2x5Z29uIGNsYXNzPSJjbHMtMiIgcG9pbnRzPSI0OC40NCAxMjguMjYgNDguNDQgNzkuMjYgNS44OCAxMDMuNjYgNDguNDQgMTI4LjI2Ii8%2BPC9zdmc%2B&logoColor=white)](https://github.com/meshery/meshery)
[![Merged PRs](https://img.shields.io/badge/Merged%20PRs-8957e5?style=for-the-badge&logo=git&logoColor=white)](https://github.com/meshery/meshery/pulls?q=is%3Apr+author%3AAnupamKumar-1)

</div>

- Fixed the design **filler stage** dropping text around `$(#ref...)` references in namespace, `dependsOn`, version and kind fields — [PR #25246](https://github.com/meshery/meshery/pull/25246) and released in [v1.0.87](https://github.com/meshery/meshery/releases/tag/v1.0.87)
- Fixed **`SafeDialContext`** to try every validated resolved IP, with per-attempt time budgets under the overall timeout and SSRF validation still applied before any dial — [PR #25271](https://github.com/meshery/meshery/pull/25271)
- Fixed relationship evaluation coalescing to key by request body, survive leader cancellation, and cap concurrent runs at 8 — [PR #25435](https://github.com/meshery/meshery/pull/25435) and released in [v1.0.88](https://github.com/meshery/meshery/releases/tag/v1.0.88)
</td>
<td width="50%" valign="top">

<div align="center">

[![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://github.com/tensorflow/tensorflow)
[![Merged PR](https://img.shields.io/badge/Merged%20PRS-8957e5?style=for-the-badge&logo=git&logoColor=white)](https://github.com/tensorflow/tensorflow/pulls?q=is%3Apr+author%3AAnupamKumar-1)

</div>

- Fixed **`tf.reshape()`** to reject multiple **`-1`** dimensions, matching eager and `jit_compile=True` behavior — [PR #125093](https://github.com/tensorflow/tensorflow/pull/125093)
- Fixed **`tf.tuple()`** `AttributeError` for `tf.Variable` inputs under `tf.function` by routing them through `convert_to_tensor()` instead of skipping conversion — [PR #125420](https://github.com/tensorflow/tensorflow/pull/125420)
- Fixed **`tf.tuple()`** to consistently reject nested structures across eager and graph execution — [PR #124931](https://github.com/tensorflow/tensorflow/pull/124931)
- Fixed eager **`tf.while_loop`** corrupting shape for single-element loop variables when the body returned a bare Tensor — [PR #125616](https://github.com/tensorflow/tensorflow/pull/125616)

<div align="center">


[![Microsoft VS Code](https://img.shields.io/badge/Microsoft-VS%20Code-5E5E5E?style=for-the-badge&logo=data:image%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyByb2xlPSJpbWciIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48dGl0bGU%2BTWljcm9zb2Z0PC90aXRsZT48cGF0aCBmaWxsPSIjZmZmZmZmIiBkPSJNMCAwaDExLjM3N3YxMS4zNzJIMFYwem0xMi42MjMgMEgyNHYxMS4zNzJIMTIuNjIzVjB6TTAgMTIuNjIzaDExLjM3N1YyNEgwVjEyLjYyM3ptMTIuNjIzIDBIMjRWMjRIMTIuNjIzVjEyLjYyM3oiLz48L3N2Zz4%3D&logoColor=white&labelColor=5E5E5E)](https://github.com/microsoft/vscode)
[![Merged PRs](https://img.shields.io/badge/Merged%20PR-8957e5?style=for-the-badge&logo=git&logoColor=white)](https://github.com/microsoft/vscode/pulls?q=is%3Apr+author%3AAnupamKumar-1)

</div>

- Fixed `fix(chat)` — preserved an inline `#file:` reference when editing text before it; edits that touch the reference still remove it, while non-overlapping edits now recompute the reference range from the net offset delta — shipped in [VS Code 1.139](https://code.visualstudio.com/updates/v1_139) — [PR #333965](https://github.com/microsoft/vscode/pull/333965)

<div align="center">
  
[![Prisma ORM](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://github.com/prisma/prisma)
[![Merged PRs](https://img.shields.io/badge/%20Merged%20PRs-8957e5?style=for-the-badge&logo=git&logoColor=white)](https://github.com/prisma/prisma/pulls?q=is%3Apr+author%3AAnupamKumar-1)

</div>

- Fixed the **Microsoft SQL Server adapter** — [PR #29630](https://github.com/prisma/prisma/pull/29630), shipped in [**Prisma ORM 7.9.0**](https://github.com/prisma/prisma/releases/tag/7.9.0)
- Resolved incorrect **`P2002` `modelName`** resolution in nested-create unique constraint errors, across adapters — [PR #29628](https://github.com/prisma/prisma/pull/29628)

</td>
</tr>
</table>
<br>

<div><a href="https://cloud.layer5.io/user/64a57ad4-0fd6-4444-88d5-4ad5cdfa7ca8?tab=badges&badge=first-design" alt="First Design" ><img width="175px" height="252px" src="https://badges.layer5.io/assets/badges/first-design/first-design.png" alt="First Design" /></sup></div>

## 🌐 Connect

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-AnupamKumar--1-24292e?style=for-the-badge&logo=github&logoColor=white)](https://github.com/AnupamKumar-1)
[![Email](https://img.shields.io/badge/Email-Contact%20Me-185fa5?style=for-the-badge&logo=gmail&logoColor=white)](mailto:anupam2025kumar@gmail.com)

</div>
