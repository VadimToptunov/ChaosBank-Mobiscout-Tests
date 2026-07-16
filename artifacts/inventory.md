# Screen inventory — `VadimToptunov.ChaosBank`

2 screen(s) discovered by autonomous crawl.

## Screen 1 · native · ios
_13 element(s) · fingerprint `338ad6020231`_

| Element | Type | Locator | Interactive |
|---|---|---|---|
| ChaosBank | generic | `accessibility_id=ChaosBank` |  |
| Window | generic | — |  |
| Other | generic | — |  |
| Other | generic | — |  |
| Other | generic | — |  |
| Other | generic | — |  |
| Building | image | `accessibility_id=auth.gate` |  |
| ChaosBank | text | `accessibility_id=auth.gate` |  |
| Welcome back | text | `accessibility_id=auth.gate` |  |
| Log in | button | `accessibility_id=auth.gate` | ✓ |
| Globe | image | `accessibility_id=globe` |  |
| Log in | text | `accessibility_id=Log in` |  |
| Sign in opens a secure web page | text | `accessibility_id=auth.gate` |  |

## Screen 2 · hybrid · ios
_28 element(s) · fingerprint `f2e1ad8525e4`_

| Element | Type | Locator | Interactive |
|---|---|---|---|
| ChaosBank | generic | `accessibility_id=ChaosBank` |  |
| Window | generic | — |  |
| Other | generic | — |  |
| Other | generic | — |  |
| Other | generic | — |  |
| Other | generic | — |  |
| Other | generic | — |  |
| Other | generic | — |  |
| auth.webSheet | generic | `accessibility_id=auth.webSheet` |  |
| Sign in | generic | `accessibility_id=Sign in` |  |
| Cancel | generic | `accessibility_id=auth.webCancel` |  |
| Other | generic | — |  |
| Cancel | button | `accessibility_id=auth.webCancel` | ✓ |
| Sign in | text | `accessibility_id=Sign in` |  |
| Other | generic | — |  |
| Other | generic | — |  |
| Other | generic | — |  |
| Other | generic | — |  |
| WebView | webview | — |  |
| WebView | webview | — |  |
| Vertical scroll bar, 1 page | generic | `accessibility_id=Vertical scroll bar, 1 page` |  |
| Other | generic | — |  |
| Horizontal scroll bar, 1 page | generic | `accessibility_id=Horizontal scroll bar, 1 page` |  |
| Other | generic | — |  |
| Vertical scroll bar, 1 page | generic | `accessibility_id=Vertical scroll bar, 1 page` |  |
| Other | generic | — |  |
| Horizontal scroll bar, 1 page | generic | `accessibility_id=Horizontal scroll bar, 1 page` |  |
| Other | generic | — |  |

## Discovered flows
| From | Tap | To |
|---|---|---|
| Screen 1 | Log in | Screen 2 |
| Screen 2 | Cancel | Screen 1 |

## Interaction graph
_2 screens · 2 transitions · max depth 1 · 1 cycle(s) · 0 dead-end(s) · 0 unreachable_


```mermaid
flowchart TD
    N1(["Screen 1<br/>native·ios · 13 el"])
    N2["Screen 2<br/>hybrid·ios · 28 el"]
    N1 -->|"tap Log in (button)"| N2
    N2 -->|"tap Cancel (button)"| N1
    classDef deadend stroke-dasharray: 5 5;
```

## Accessibility
No accessibility issues found (all interactive elements are labelled).
