# Razvan Cristofor

**Full-stack developer · Web, Android, iOS & desktop**  
[razvancristofor.ro](https://razvancristofor.ro)

I build software for real-time voice calls, workforce management and commerce. My work spans mobile and desktop clients, backend services, database design and the recovery logic that keeps them in sync.

## Selected engineering work

### Real-time voice AI
I built a phone assistant that streams call audio through speech recognition, a language model and speech synthesis. One of the hardest parts is knowing when to respond. The turn controller gives callers more time after a hesitation, cancels a pending response if they resume speaking and filters out repeated transcript segments.

*Twilio Media Streams · Deepgram · OpenAI · ElevenLabs · TypeScript*

### Cross-platform workforce management
A worker clocks in, the server saves the shift, and the connection drops before the app receives confirmation. I built the reconciliation logic to check the exact shift against server state before treating the operation as successful. The app reconnects automatically and pauses scans while it has only cached data.

*Kotlin Multiplatform · Compose Multiplatform · Swift · Next.js*

### E-commerce infrastructure
I built background processing for payment checks and shipment tracking. Each worker claims a job inside a database transaction and receives a unique lease. If another worker takes over, the original worker can no longer overwrite the new result. The same backend handles expiring stock reservations.

*Next.js · TypeScript · PostgreSQL*

### [VR – Hub Management](https://github.com/Winleaks/vr-manager-windows)
I built a Windows application that connects production, inventory and cash management. Recording a production run updates raw materials and finished goods in one transaction. If a sale exceeds available stock, the system rejects it without leaving partial accounting entries. I added regression tests for both cases.

*Electron · React · SQLite · [Transaction tests](https://github.com/Winleaks/vr-manager-windows/blob/main/electron/database/inventoryTransactions.test.mts)*

## Open source

- **[Puddle #219](https://github.com/ezp2p/puddle/pull/219) · Merged** — Fixed stale peer discovery by republishing a seeder’s address when its public endpoint changes. Added regression coverage for network joins and address changes.
- **[Microsoft Azure Functions for VS Code #5459](https://github.com/microsoft/vscode-azurefunctions/pull/5459) · Pull request** — Added SignalR configuration guidance to the template picker and six tests covering project and function creation across PowerShell and C#.
