# Briefly AI Beta Launch QA Plan

**Milestone:** Briefly AI beta-launch quality gate  
**Document owner:** QA specialist  
**Execution mode:** Manual testing against the deployed beta environment until the product repository, routes, data model, and automation harness are available  
**Priority:** Release blocking  
**Target deadline:** Complete before beta release candidate sign-off  
**Estimated effort:** 3-5 QA days for initial execution, plus retest cycles for fixes  
**Dependencies:** Final design sign-off, development-complete beta build, stable beta environment, QA accounts, representative test data, browser/device access, analytics or performance tooling access

## 1. Purpose

This plan is the source-of-truth QA process artifact for the Briefly AI beta launch. It turns the quality milestone into an executable manual plan covering:

1. Core user-journey functional coverage.
2. Accessibility verification for primary flows against WCAG 2.1 AA expectations.
3. Performance verification, including the requirement that initial usable page load completes in under 3 seconds on the defined standard connection.
4. Defect severity, reporting, tracking, retest, and release sign-off rules.

Because this repository contains no application code, test runner, routes, dependency manifest, or environment configuration, this document does not invent automated tests or synthetic scripts. QA must execute this plan against the actual Briefly AI beta environment or product repository when available.

## 2. Milestone Task Summary

| Task | Acceptance area | Owner | Priority | Evidence required |
| --- | --- | --- | --- | --- |
| Validate core beta user journey | Functional quality | QA | P0 | Completed functional matrix with pass/fail status, defect links, screenshots or recordings for failures |
| Validate accessibility | WCAG 2.1 AA primary-flow accessibility | QA with design/dev support | P0 | Completed accessibility checklist, tool output where available, screen-reader notes, exception list |
| Validate performance | Page-load and interaction responsiveness | QA with engineering support | P0 | Performance run log with device, browser, network, timings, and trace/screenshots |
| Validate release readiness | Severity, open-risk, and sign-off control | QA lead, product, engineering | P0 | Defect summary, exit-criteria review, signed release decision |

## 3. Scope

### In scope

- Beta environment smoke test before detailed QA begins.
- Account access and session behavior for supported beta roles.
- Onboarding or first-run setup if present in the beta build.
- Creating or submitting a Briefly AI request.
- Reviewing generated output.
- Editing, regenerating, accepting, saving, exporting, or sharing generated output where applicable.
- Empty states, validation errors, system errors, and recoverable failure paths.
- Primary browser and device coverage defined for the beta release.
- Accessibility checks for every primary flow listed in the functional matrix.
- Performance checks for initial load and key interaction points.
- Defect severity classification, retest, and release sign-off.

### Out of scope until the product environment is available

- Repository-level automated unit, integration, or end-to-end tests.
- Synthetic load testing beyond the beta page-load target.
- Security penetration testing unless separately commissioned.
- Production monitoring validation after beta launch.
- Platform-specific native mobile testing unless beta scope includes a native app.

## 4. Assumptions and Environment Binding

Before execution, QA must replace or complete the placeholders below so results are auditable:

| Field | Value |
| --- | --- |
| Beta environment URL | `[enter URL]` |
| Build/version under test | `[enter build ID, commit, release tag, or deploy timestamp]` |
| Test account roles | `[enter roles and account IDs; do not store passwords here]` |
| Supported browsers | `[for example: latest Chrome, Firefox, Safari, Edge]` |
| Supported devices/viewports | `[enter desktop, tablet, mobile, or responsive breakpoints]` |
| Standard performance connection | `[enter profile; recommended: broadband-equivalent connection with throttling documented]` |
| Test data source | `[enter seed data, fixtures, or manual setup steps]` |
| Defect tracker/project | `[enter tracker and project/component]` |

Assumptions:

- Design and development are complete enough that core beta flows should work end to end.
- QA has permission to create, modify, export, and delete test content in the beta environment.
- Any external AI, email, storage, billing, or sharing integrations required by the beta are enabled or intentionally mocked with documented behavior.
- If a scenario is not applicable to the beta build, QA records it as `N/A` with a reason and obtains product-owner confirmation.

## 5. Entry Criteria

Testing must not begin until all entry criteria are satisfied or formally waived by the QA lead and product owner.

| # | Entry criterion | Status | Owner/notes |
| --- | --- | --- | --- |
| EC-1 | Design is complete and available for QA reference, including expected copy, states, and responsive behavior. | `[Pass/Fail/Waived]` | |
| EC-2 | Development for the beta scope is complete and deployed to a stable beta environment. | `[Pass/Fail/Waived]` | |
| EC-3 | Build/version under test is identified and will not change during a test pass without restart approval. | `[Pass/Fail/Waived]` | |
| EC-4 | QA test accounts exist for each supported role and state, including new-user and returning-user states. | `[Pass/Fail/Waived]` | |
| EC-5 | Representative test data is available for successful, empty, long-content, invalid, and error scenarios. | `[Pass/Fail/Waived]` | |
| EC-6 | Supported browsers/devices or approved emulators are available. | `[Pass/Fail/Waived]` | |
| EC-7 | Defect tracker, severity rules, and release-blocking rules are agreed. | `[Pass/Fail/Waived]` | |
| EC-8 | Performance measurement method, network profile, run count, and target pages are agreed. | `[Pass/Fail/Waived]` | |

## 6. Exit Criteria and Release-Blocking Rules

### Exit criteria

Beta may be recommended for release only when all criteria below are met or explicitly accepted as exceptions in the sign-off section.

| # | Exit criterion | Required result |
| --- | --- | --- |
| XC-1 | All in-scope functional scenarios executed | 100% executed with `Pass`, `N/A with approval`, or documented exception |
| XC-2 | Critical and high defects | 0 open critical defects and 0 open high defects |
| XC-3 | Medium defects | Product and engineering accept any open medium defects with mitigation or post-beta owner/date |
| XC-4 | Accessibility | WCAG 2.1 AA checklist executed for primary flows with no open critical/high accessibility defects |
| XC-5 | Performance | Initial usable page load is under 3 seconds for target pages on the standard connection, or exception is signed off |
| XC-6 | Retest | All fixed critical/high defects are retested and verified in the release-candidate build |
| XC-7 | Evidence | Execution logs, defect links, and sign-off records are complete |

### Release-blocking rules

A beta release is blocked if any of the following are true:

- Any open critical or high defect remains in the beta scope.
- A user cannot complete a primary journey: access account, onboard, submit a Briefly AI request, review output, and save/export/share when that feature is in scope.
- Primary flows cannot be completed with keyboard-only navigation.
- Page load for a target page is 3 seconds or greater on the defined standard connection for the final accepted measurement set.
- Required legal, privacy, account, or data-loss behavior is broken.
- Required test evidence or release sign-off is missing.

## 7. Functional Test Matrix

Use this matrix as an executable manual checklist. Add product-specific IDs, URLs, and expected results before execution.

| ID | Flow/scenario | Preconditions | Steps summary | Expected result | Status | Evidence/defect |
| --- | --- | --- | --- | --- | --- | --- |
| F-01 | Environment smoke | Beta URL and build available | Open beta URL, verify app shell, static assets, and API-dependent areas load | No blocking errors; correct build/version visible or confirmed | `[Pass/Fail/N/A]` | |
| F-02 | New-account access | New QA account or invite | Register, accept invite, or sign in through supported beta path | User reaches authenticated first-run state | `[Pass/Fail/N/A]` | |
| F-03 | Returning-user access | Existing QA account | Sign in, refresh, close/reopen browser, return to app | Session behavior matches design and security expectations | `[Pass/Fail/N/A]` | |
| F-04 | Onboarding or first-run setup | New authenticated user | Complete required profile, preference, or tutorial steps | User can finish setup and reach the main Briefly AI workflow | `[Pass/Fail/N/A]` | |
| F-05 | Submit a standard Briefly AI request | Authenticated user with normal test data | Enter representative input and submit request | Request is accepted; loading/progress state is clear | `[Pass/Fail/N/A]` | |
| F-06 | Review generated output | Completed request | Inspect generated summary/output and supporting UI | Output is displayed completely with clear actions and no layout breakage | `[Pass/Fail/N/A]` | |
| F-07 | Edit generated output | Completed request with editable output | Modify generated content and save/apply changes | Edits persist after navigation or refresh as designed | `[Pass/Fail/N/A]` | |
| F-08 | Regenerate output | Completed request | Trigger regeneration or retry with same/modified input | New output or retry result appears without losing required user data | `[Pass/Fail/N/A]` | |
| F-09 | Save/export/share output | Generated output and feature enabled | Save, export, copy, download, or share using supported beta method | Artifact is created or shared correctly; user receives confirmation | `[Pass/Fail/N/A]` | |
| F-10 | Empty input validation | Authenticated user | Attempt to submit without required input | Submission is blocked with clear, accessible validation messaging | `[Pass/Fail/N/A]` | |
| F-11 | Long or complex input | Authenticated user with edge-case data | Submit maximum-length or complex representative content | App handles input within defined limits; errors are clear if limit exceeded | `[Pass/Fail/N/A]` | |
| F-12 | Recoverable service error | Error condition available or simulated by environment | Trigger failed generation, network interruption, or integration error | User sees clear error, can retry or recover, and data is not silently lost | `[Pass/Fail/N/A]` | |
| F-13 | Navigation and unsaved changes | Editable content present | Navigate away, back, refresh, and use browser controls | App preserves state or warns about loss according to design | `[Pass/Fail/N/A]` | |
| F-14 | Responsive layout | Supported viewports | Repeat primary request and review flow on each supported viewport | Core controls remain visible, usable, and correctly ordered | `[Pass/Fail/N/A]` | |
| F-15 | Logout/session end | Authenticated user | Log out, use back button, revisit protected URL | User is signed out; protected data is not exposed | `[Pass/Fail/N/A]` | |

## 8. Accessibility Checklist (WCAG 2.1 AA Primary Flows)

Run these checks for each primary flow: account access, onboarding, request submission, output review/edit/regeneration, save/export/share, and error recovery.

| ID | Check | WCAG 2.1 AA focus | Status | Evidence/notes |
| --- | --- | --- | --- | --- |
| A-01 | Keyboard-only navigation reaches every interactive control in a logical order. | 2.1.1 Keyboard, 2.4.3 Focus Order | `[Pass/Fail/N/A]` | |
| A-02 | Visible focus indicator is present and not obscured for all controls. | 2.4.7 Focus Visible | `[Pass/Fail/N/A]` | |
| A-03 | No keyboard trap occurs in dialogs, menus, editors, or generated-output controls. | 2.1.2 No Keyboard Trap | `[Pass/Fail/N/A]` | |
| A-04 | Pages use meaningful titles, headings, and landmarks for navigation. | 2.4.2 Page Titled, 2.4.6 Headings and Labels, 1.3.1 Info and Relationships | `[Pass/Fail/N/A]` | |
| A-05 | Form fields and controls have accessible names, labels, instructions, and required-state indications. | 1.3.1, 3.3.2 Labels or Instructions, 4.1.2 Name Role Value | `[Pass/Fail/N/A]` | |
| A-06 | Validation and system errors are announced or discoverable by screen-reader users and identify how to recover. | 3.3.1 Error Identification, 3.3.3 Error Suggestion, 4.1.3 Status Messages | `[Pass/Fail/N/A]` | |
| A-07 | Color contrast for text meets at least 4.5:1 for normal text and 3:1 for large text. | 1.4.3 Contrast Minimum | `[Pass/Fail/N/A]` | |
| A-08 | Non-text UI indicators, icons, focus outlines, and control boundaries meet 3:1 contrast where required. | 1.4.11 Non-text Contrast | `[Pass/Fail/N/A]` | |
| A-09 | Information is not conveyed by color alone. | 1.4.1 Use of Color | `[Pass/Fail/N/A]` | |
| A-10 | Layout supports 200% zoom and responsive reflow without loss of content or functionality. | 1.4.4 Resize Text, 1.4.10 Reflow | `[Pass/Fail/N/A]` | |
| A-11 | Text spacing changes do not break primary content or controls. | 1.4.12 Text Spacing | `[Pass/Fail/N/A]` | |
| A-12 | Motion, loading, or generated-content animations respect reduced-motion settings where relevant and do not block comprehension. | 2.2.2 Pause Stop Hide, 2.3.3 Animation from Interactions | `[Pass/Fail/N/A]` | |
| A-13 | Screen-reader smoke test announces page context, controls, loading states, generated results, errors, and confirmations. | 4.1.2 Name Role Value, 4.1.3 Status Messages | `[Pass/Fail/N/A]` | |
| A-14 | Pointer gestures have simple alternatives; drag, hover, or complex gestures are not required for core tasks. | 2.5.1 Pointer Gestures, 2.5.3 Label in Name | `[Pass/Fail/N/A]` | |

Recommended tools may include browser accessibility inspectors, axe or equivalent automated scanning, keyboard-only manual checks, color-contrast tools, and at least one screen reader appropriate to the operating system. Automated scans are supporting evidence, not a substitute for manual keyboard and screen-reader checks.

## 9. Performance Checklist

### Target definition

- **Requirement:** Initial usable page load for each target page must be under 3 seconds.
- **Metric:** Time from navigation start to the point at which the page is visually loaded and the primary user action is usable. Record Largest Contentful Paint, load event, and any custom app-ready marker if available.
- **Standard connection:** Record the exact browser/network profile used. If no product-specific standard exists, use a documented broadband-equivalent profile and keep it consistent across all runs.
- **Run count:** Minimum 5 cold-cache runs per target page/browser profile. Use the median for pass/fail and record outliers.
- **Evidence:** Attach performance trace, screenshot, browser devtools output, WebPageTest/Lighthouse output if used, and run log.

### Target pages and flows

| ID | Target | Measurement point | Pass target | Runs | Median | Status | Evidence/defect |
| --- | --- | --- | --- | --- | --- | --- | --- |
| P-01 | Public or unauthenticated landing/sign-in page | Initial usable load | `< 3.0s` | `5` | `[enter]` | `[Pass/Fail/N/A]` | |
| P-02 | Authenticated app home/dashboard | Initial usable load after sign-in | `< 3.0s` | `5` | `[enter]` | `[Pass/Fail/N/A]` | |
| P-03 | Briefly AI request creation page/state | Initial usable request input | `< 3.0s` | `5` | `[enter]` | `[Pass/Fail/N/A]` | |
| P-04 | Generated output review page/state | Initial usable review controls after result is available | `< 3.0s` | `5` | `[enter]` | `[Pass/Fail/N/A]` | |
| P-05 | Save/export/share flow | Confirmation or artifact availability after user action | Product-approved target or note if not applicable | `5` | `[enter]` | `[Pass/Fail/N/A]` | |

### Performance run log template

| Run | Date/time | Build | Device/CPU | Browser/version | Viewport | Network profile | Cache state | Target ID | Usable load time | LCP | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | | | | | | | Cold | | | | |
| 2 | | | | | | | Cold | | | | |
| 3 | | | | | | | Cold | | | | |
| 4 | | | | | | | Cold | | | | |
| 5 | | | | | | | Cold | | | | |

Any target with a median of 3.0 seconds or greater fails the performance gate unless a written release exception is approved in the sign-off section.

## 10. Defect Severity Definitions

| Severity | Definition | Beta-launch examples | Release impact |
| --- | --- | --- | --- |
| Critical | Prevents use of the product, causes data loss, exposes private data, breaks authentication/security, or has no reasonable workaround. | Cannot sign in; generated content disappears after save; another user's data is visible; app is unavailable. | Blocks beta release. |
| High | Breaks a primary beta flow or WCAG/performance release gate, or has a difficult workaround. | Cannot submit a Briefly AI request in a supported browser; keyboard users cannot complete primary flow; target page load is at or above 3 seconds. | Blocks beta release. |
| Medium | Impairs an important secondary behavior but has a reasonable workaround and does not violate a release gate. | Export filename is wrong; non-primary browser layout issue; retry messaging is confusing but recovery works. | Requires product/engineering acceptance if open. |
| Low | Cosmetic, copy, minor inconsistency, or low-risk issue that does not affect task completion. | Minor alignment issue; typo; non-blocking visual polish. | May ship with backlog owner/date. |

Severity can be raised when a defect affects many users, appears in multiple primary flows, harms trust, or creates legal/privacy risk.

## 11. Defect Report Expectations

Every defect must include:

- Clear title with affected area and symptom.
- Build/version, environment URL, device, OS, browser/version, viewport, account role, and test data used.
- Steps to reproduce from a clean state.
- Expected result and actual result.
- Severity and rationale using the definitions above.
- Screenshots, video, console/network logs, performance traces, or accessibility output as applicable.
- Frequency and scope: once, intermittent, every time; one browser/device or all tested.
- Workaround, if any.
- Linked test case ID from this plan.
- Retest notes and final verification build when fixed.

## 12. Execution Status Tracking

### Test pass summary

| Area | Total | Passed | Failed | Blocked | N/A approved | Completion % | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Functional | | | | | | | |
| Accessibility | | | | | | | |
| Performance | | | | | | | |
| Retest | | | | | | | |

### Open defect summary

| Severity | Open count | IDs | Owner | Release decision |
| --- | --- | --- | --- | --- |
| Critical | | | | Must be 0 to ship |
| High | | | | Must be 0 to ship |
| Medium | | | | Requires accepted risk |
| Low | | | | Backlog allowed |

### Daily QA status template

| Date | Build | Completed today | New defects | Fixed/retested | Blockers/dependencies | Next focus |
| --- | --- | --- | --- | --- | --- | --- |
| | | | | | | |

## 13. Sign-off Template

Complete this section for the final release-candidate build.

| Sign-off item | Result/notes |
| --- | --- |
| Release-candidate build/version | |
| Functional execution complete | `[Yes/No]` |
| Accessibility execution complete | `[Yes/No]` |
| Performance execution complete | `[Yes/No]` |
| Open critical defects | `0 required` |
| Open high defects | `0 required` |
| Open medium/low defects accepted | `[list IDs and owners]` |
| Approved exceptions or waivers | `[list with rationale, owner, expiry/follow-up date]` |
| Remaining launch risks | |
| QA recommendation | `[Approve beta / Do not approve beta]` |

| Role | Name | Decision | Date | Notes |
| --- | --- | --- | --- | --- |
| QA lead | | `[Approve/Reject]` | | |
| Product owner | | `[Approve/Reject]` | | |
| Engineering lead | | `[Approve/Reject]` | | |
| Design/accessibility owner, if applicable | | `[Approve/Reject]` | | |

A beta release is not approved until all required signers approve or document an explicit exception for any unmet non-blocking criterion. Critical and high defects cannot be waived without executive release-risk approval.
