# Assistant interface

## Entry and setup

On a compatible host, choose **助手** in the global hamburger menu. This opens a
namespaced module page in Cockpit's existing SPA and React tree. The URL supports
direct entry, refresh, and browser forward/back navigation. It is not a dialog,
portal overlay, separate site, or second React root.
The frontend uses a public owner draft, not a native-session draft or prompt
sender. Its Composer, Message and Attachment components come from the same
`context.components` entry as the host. The left arrow navigates explicitly to
Cockpit's home/session list; it never blindly goes back to an external history
entry. Header controls use exact Lucide 1.46.0 nodes through host React, public
`ck-icon-button` targets and `ck-icon ck-icon-lg` sizing. The package includes the
upstream Lucide license.

The host owns the module page's viewport bounds and opaque surface; Assistant
keeps the shared conversation header outside its transcript scroller. Viewport
coverage (including PWA layout) must be fixed in the host container, not with a
second fixed wrapper, transparent-header workaround or module-owned safe-area
padding. The compact header and unified readiness control are one presentation:
status changes and opening details must not move the header or hide the Composer.
Synthetic browser coverage checks header geometry across viewport resizing,
scrolling and status changes; it does not prove real-device PWA behavior.

Each opening freshly checks the **coordinator** session. Memory is not required
or run in this version. Status distinguishes
checking, unbound, unloaded, invalid, unknown and ready. One header status control
shows a check only when coordinator readiness permits sending, the fresh check
and initial history load have finished without errors, and SSE is connected.
Otherwise it shows a spinner (static when reduced motion is requested), meaning
not ready, not necessarily an operation in progress. Draft content and pending
submissions do not determine this infrastructure status or change send rules.
Its accessible name and tooltip identify readiness; keyboard or touch activation
opens both coordinator and connection details, passive refresh and reconnection.
Escape closes the details and returns focus to the same control. Normal status sentences do not
occupy the reading area. History and draft editing remain available while
sending is disabled.

Choose coordinator when creating a session or adding roles in Cockpit.
The host's saved-role callback registers the carrier even when the role is not
ready yet. Registration does not prove application or readiness. There is no
settings panel or manual session-ID, creation, binding, reception-enrollment or
default-scope form. Unbound status details explain the normal role workflow.
Existing explicit backend binding APIs remain available for recovery.

When the fresh opening snapshot identifies an already-bound unloaded carrier,
the frontend makes a separate `/roles/activate` mutation with a stable request ID
and the captured coordinator/session pair. The backend verifies that
pair before loading that already-bound unloaded carrier.
Opening never creates or replaces carriers, scans directories for bindings,
reloads loaded sessions, changes models or forces pending roles to apply on an
already-loaded carrier. Refresh is read-only. Cold-loading an unloaded carrier
includes the host's ordinary native tool initialization and validation, but
Assistant adds no extra resource repair, forced reload or automatic enablement
of disabled resources. Users handle pending roles on loaded sessions or disabled
resources in Cockpit, then refresh. A loaded registered carrier can still remain
not ready.
Unknown load state is not treated as unloaded or ready. Ordinary session metadata
is discovered automatically; all new ordinary primary replies and native
questions enter its conversation, not native session user messages or internal
role output. No reception enrollment is required.

Activation retains the exact `activate:<requestId>` receipt through page navigation.
Pending and unknown operations block a fresh automatic activation request in
the current frontend lifetime.
Role status details show pending or unconfirmed setup without technical receipt
controls. Recovery inspects the current-process receipt through `GET /operations/:id`,
not another mutation. These setup receipts are not a persistent effects table;
after a backend restart they may be unavailable and actual Host state must be
inspected instead. A completed receipt is not readiness: the UI refreshes the passive readiness endpoint.
Refresh itself never activates. An attempted binding vector is not automatically
retried until its originally unloaded roles have subsequently been observed ready.

## Conversation

An empty timeline is blank. There is no duplicate conversation heading, empty
state paragraph, static message label, or permanent composer help text. Necessary
loading indicators, actionable errors, questions, and their original options remain.

The reading area is ordinary conversation, using the host's shared message
presentation for user bubbles, assistant bodies, Markdown, timestamps and
attachments. User originals appear immediately, once, without topic labels.
Related replies appear with their original text before classification. Attribution
later adds a plain title listing the related topics to that same message, without
another bubble, UUID label, scroll movement or unread increment.

Only user speech, original ordinary-session replies and necessary questions
appear in the main flow. Internal role output, generated prompts, wake receipts
and lifecycle diagnostics are not chat bubbles. A newer snapshot updates the
same original message without duplicating or rewriting its body. Topic colors
are not used.

Coordinator clarification is local to the original message. A question box
under that message preserves its question and answer record. Until answered,
the original stays unprocessed and is not repeatedly classified or delivered.
Answering that box supplies context for that exact original; it is not a new
ordinary user message and does not change where the main Composer sends.

Markdown uses Chat's shared host renderer rather than an Assistant-specific
parser or stylesheet. Fenced code, tables, lists and long text use the same
semantics and presentation in both themes.

### Shared presentation boundary

`conversationFrame`, `conversationHeader`, `conversationTranscript`, `chatMessage`,
`composer`, `composerEditor` and `button` come from the public component registry. Native Chat and
Assistant use the same frame, header arrangement, input-notice region, transcript
and Composer dock/card, not separately copied layouts. Questions and their original options are
ordinary Markdown in the same message body, without business-question choice
buttons or quick-fill actions. Message-local coordinator clarifications use a
separate business-owned box composed from public Chat messages, buttons and the
shared Composer editor. The box is not a private import of the native decision
component and does not call a native ask handler.

The public `conversation.useScroll` hook owns the same reading anchors, history
prepend holding during gestures, resize following and return-to-latest behavior
as native Chat. Assistant does not write scroll positions or install a second
ResizeObserver. Topic headings use the optional header slot inside the original
shared message row; attribution does not replace that row or mark new content.
Row and scroll identities use the original message identity, not its current
snapshot revision. History merges and source, attribution or question updates
retain the mounted row and reading anchor. Clarification records remain children
of that row, keyed by their own stable clarification identity.
The module requires `conversationPresentationVersion === 1` from its genuinely
published SDK, with no private imports or local SDK shim.

Remaining differences are business-owned content: the Assistant title, minimal
readiness control and its details, truthful errors/unknown-send notices,
and the plain topic title on assistant replies. History retrieval, new-content
classification, routing and owner drafts remain Assistant's responsibility.
Native session execution controls are absent. Ordinary business-question answers
use the main Composer; only a local clarification uses its message-bound input.

### Input

Every new input is an ordinary message, without quote selection or `replyTo`.
The coordinator maintains flat topics and their current session mappings, using
relevant context and pending questions to choose a recipient. It asks a short destination clarification
only when the target is genuinely ambiguous, not to renegotiate the user's
business decision. A topic change does not force a reply to an unrelated question.

Native questions retain their recorded options and free-text limits. Users type
their answer into the same Composer; no option click binds the next message to a
hidden anchor or sends it automatically. Other comments and follow-up
questions can be entered normally. When routing to a native ask, the backend
checks its real session/request identity and pending state, preserves the user's
wording and respects native freeform/attachment restrictions. Accepting new input
does not establish that a selected native route supports it.

The shared Composer owns keyboard/IME behavior: desktop Enter submits,
Shift+Enter inserts a line break; touch input keeps Enter for typing and supports
the explicit send button. The editor remains the public Composer even when a
displayed question accepts only listed options.

The input is sent through Assistant's `/messages`, never the background native
Chat. Public File/Speech enhancements attach to this same host-issued draft;
Assistant does not import their stores, implement upload/recording UI, or
fabricate a session ID. Text and attachment-only submissions follow the same
adapter for buttons and captured Speech sends. New messages can carry attachments
before their destination is known. A native ask cannot receive attachments; the
backend rejects that route without dropping attachments or silently sending a
normal prompt instead.
The backend checks coordinator readiness before accepting new input.
Saved input is already visible while classification and dispatch proceed.
Acceptance is neither proof of delivery nor proof the receiver completed its
work. Failures preserve input and IDs. Unknown sends are reconciled against the
original receipt without another POST; they never trigger an automatic resend.
Technical receipt details are not a normal conversation control.

## History and lifecycle

Opening loads the latest 50 message snapshots, then connects full-message SSE
from the loaded watermark. Earlier history is explicit bounded upward paging.
When a history page contains only hidden diagnostic records, the same read
continues through bounded older pages until conversation is found or history
ends. An entirely diagnostic history leaves the conversation area blank.
The initial applied cursor is the page's global `watermark`, not its last display
sequence. Duplicate or stale stream revisions are ignored. Revision gaps are
normal: each message keeps only its latest snapshot, not a publication log.
Reconnection reads current snapshots ordered by increasing revision before
resuming the stream. Hidden messages also advance this cursor. History paging
keeps a separate `before` sequence, so a streamed update to an older message cannot
skip unloaded history. This never uses host chat history or reloads every table
per message. Invalid frames, cursor mismatches and stream failures are explicit
errors; recovery resumes from the last applied revision, without guessing.

There is one main reading scroller. It initially positions at the latest content,
preserves position when older items are prepended, and follows new messages only
while following is active. Otherwise Chat's shared return-to-latest action lets
the reader choose to return, using Chat's own distance threshold and new-content
label rather than a separate unread counter. Only newly visible conversation marks new content,
not system records, corrections or new revisions of an existing message.
Beginning an explicit owner-draft submission resumes following for both Composer
and captured Speech sends; passive settlement of an existing submission does not.
An exhausted earlier-history control remains visible but disabled until any
gesture-held prepend is released, preserving the intermediate reading anchor.
Refresh does not move keyboard focus.

Leaving the page aborts reads and the stream, not accepted writes, and does not retire
the owner. It invalidates captured sends by advancing the business action
revision. The page's editor and enhancements unmount instead of hiding behind an
overlay; a background Chat editor cannot receive its keyboard or captured sends.
Late results clear only captured text/field versions; new text and attachments
survive.

The host persists the request ID, submission ID, complete immutable payload,
schema checkpoints and settlement journal before network dispatch. Assistant's
non-projecting business schema retains lifecycle revision and receipt indices,
not another text/revision store or a reply target. Old business drafts restore
their text, attachments, lifecycle revision and receipts but discard the obsolete
selected-reply UI state. Historical records and original accepted/unknown input
identities are not rewritten. Reload restores the original transaction as uncertain.
Recovery queries `/inputs/:requestId`, proves the complete original input, then
settles the original transaction without another POST.
Missing/mismatched receipts stay unknown. A failed field ACK is an incomplete
local cleanup, not permission to resend accepted input. Missing field schemas
block lossy text-only submission. Module revocation removes runtime authority;
the host's occurrence/generation rules govern subsequent restoration. File ACK
does not delete the persisted uploaded file needed by future delivery.

Speech reference text comes only from an already-rendered eligible Assistant
reply, bounded to the final 1,000 Unicode code points. No background Chat or
implicit history read supplies that context.

## Backend additions

These module-relative routes project the Assistant conversation and expose
bounded diagnostic receipts. They do not mirror native session history.
See [API conventions](api.md).

| Route | Result |
| --- | --- |
| `GET /timeline?limit=50` | Latest bounded message window, ascending by eternal display sequence. |
| `GET /timeline?before=N&limit=50` | Exclusive older display sequence; `{items,before,hasMore,watermark}`. |
| `GET /timeline?after=N&limit=100` | Exclusive revision recovery, ascending by `snapshotRevision`; also returns `cursor`. |
| `GET /timeline/items/:sequence` | The current message snapshot at that eternal display sequence. |
| `GET /timeline/stream?after=N` | SSE `publication` frames containing current message snapshots, with revision IDs; `Last-Event-ID` wins. |
| `GET /readiness` | Fresh passive role status; no creation, load, reload or registration. |
| `POST /roles/activate` | Stable request ID and captured `bindings: [{role:"coordinator",sessionId}]`; native-backed temporary setup receipt. |
| `GET /sessions/:id/inspect` | Explicit session model, directory, loaded state and reload flag; no catalog. |
| `GET /operations/:id` | Current-process setup receipt, or 404; absence is not proof no native action happened. |
| `GET /inputs/:requestId` | Original accepted input and bounded `topicMessages` results with delivery facts. |
| `GET /messages/:messageId/clarifications/:clarificationId` | Current source-bound clarification and recorded answer. |
| `POST /messages/:messageId/clarifications/:clarificationId` | Save `{requestId,answer}` on the exact original clarification, not a new ordinary message. |

`before` and `after` cannot be combined. Limits are 1 through 100. `watermark`
is the global highest message revision at that read, not proof the user read
it. Each `TimelineItem` has identical `id` and `messageId` containing the real
Assistant message ID, an eternal display `sequence`, and a globally monotonic
`snapshotRevision`. It includes `topicTitle`, `speaker`, `sessionId`,
native `attachments`, local `clarifications`, `diagnostic`, `deliveryIssues` and
nullable `question` (`requestId`, `state`, `stateVersion`, optional `choices` and
`allowFreeform`). The newest snapshot revision replaces the current projection,
including topic and question state; stale history responses cannot overwrite
newer SSE snapshots. Question `stateVersion` is not a stream cursor.
The service does not project an active coordinator invocation's durable
no-resend marker as an error. After a backend restart, an unfinished invocation
is reported as uncertain with a new snapshot revision, without resending it.
Public message presentation uses the stable
Assistant message identity, not a native event or revision ID.
SSE event IDs equal `snapshotRevision`, never display sequence. Updates remain at
the same display position and never create another bubble. The event name
`publication` is retained on the wire only: persistence has three tables
(`messages`, `topic_messages`, `topics`) and no publications table or replay log.

`Readiness` contains the observed coordinator session ID, model and directory,
statuses and explanations, plus `canSend`. The compatibility `receptions` field
is not a setup list or an additional frontend send requirement.
Readiness is an observation,
not a lease over future native state; races can still fail explicitly at dispatch.

## Delivery boundaries

Source merge does not install or deploy this module. Browser coverage uses
synthetic data and a pinned host UI fixture, not production sessions. Chrome
mobile emulation is not a real-device iOS keyboard/zoom or universal accessibility
certification. The backend still does not promise cross-system exactly-once
delivery or proven model completion.
