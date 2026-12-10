# BANTify

**Sales call transcripts in, reviewed Salesforce opportunity records out.**

[Live demo](https://bantify.onrender.com) · [Case study](https://munthhashoaib.com/projects/bantify.html) · [Customer demo video](https://www.youtube.com/watch?v=7Jcan-bbe40) · [Technical walkthrough](https://www.youtube.com/watch?v=7WMBaDeBP-Y) · [Product requirements](https://eager-umbra-acc.notion.site/BANTify-Product-Requirements-Document-v2-1-3ad3fe05d4b08190a98eff349aa52ede)

The live demo requires sign in. The first load can take a minute on Render's free tier.

## Business problem

After every discovery call, SDRs spend 10 or more minutes typing notes into Salesforce. Selling time disappears, records come out inconsistent, and Account Executives walk into meetings without the details that decide the deal.

Conversation intelligence tools cost $80 to $150 a seat and still leave the CRM fields empty, so teams pay for recording and do the data entry anyway.

## What I built

An SDR pastes a transcript and clicks generate.

1. The AI pulls out Budget, Authority, Need, and Timeline, scores the lead against a written rubric, and flags any competitor mentioned.
2. A second AI audits every field against the transcript and attaches the supporting quote.
3. The record is compared with past calls for the same company.
4. The SDR confirms a four item checklist. Nothing is saved or synced before that.
5. The approved record is written to Firestore as an audit trail and to Salesforce as a 13 field Opportunity.

## Results

| Measure | Result |
| --- | --- |
| Time per record | Under 3 minutes, vs 10+ minutes manual. Observed across 3 user testing with zero training. |
| Cost per run | Under 1¢ per analysis (two AI passes: extraction and judge). Break even at $4.47 per user vs $80 to $150 a seat for competitors. |
| Quality check | 100% of fields traced to a transcript quote, validated by a second AI on every run. No fabricated data reaching the CRM. |

These figures come from prototype testing. The time baseline is experience based, pending a measured pilot.

## Architecture

```
Transcript in
  → AI extraction (Gemini, written rubric and guardrails)
  → Judge validation (every field traced to a quote)
  → Historical comparison (Same / Shifted / Clarify)
  → SDR review checklist   ← the human approval gate
  → Firestore (one document per call, full audit trail)
  → Salesforce (13 structured fields via REST API)
  → Account Executive, briefed and ready
```

Two feedback loops close the system. Firestore feeds prior call records into the comparison, and the Salesforce record ID is written back into the Firestore document.

**Stack:** React 18, TypeScript, Tailwind CSS, Vite · Express server for AI and Salesforce calls · Google Gemini · Firestore with Google sign in · Salesforce REST API with custom Opportunity fields, connected through OAuth 2.0 with PKCE.

<details>
<summary>Salesforce field mapping</summary>

| Salesforce field | Content |
| --- | --- |
| Name | Opportunity name |
| StageName | "Qualification" |
| CloseDate | Today + 90 days |
| BANT_Budget__c / BANT_Authority__c / BANT_Need__c / BANT_Timeline__c | Extracted bullets, or the missing information label |
| Qualification_Status__c | Strongly / Partially / Not Yet Qualified |
| Recommended_Next_Step__c | Next step bullets |
| AE_Handover_Notes__c | Full AE briefing, including competitor context |
| Historical_Opportunity_Comparison__c | Summary of changes since the previous call, or "No previous opportunities for this company." |
| Competitor_Mentions__c | Competitor names (only when detected) |
| Description | Generation stamp with date |

</details>

## Key decisions and tradeoffs

**A second AI audits the first, with quoted evidence for every field.**
Extraction output can't be trusted into a CRM unverified. The cost is a second model call per analysis: roughly double the AI spend and about 20 extra seconds. That is acceptable because the total is still under 1¢ per run, and one fabricated field in Salesforce would cost far more in AE trust.

**A mandatory human checklist gates every record.**
Stress testing showed the biggest failure mode was reps logging AI output without reading it. The cost is deliberate friction: four confirmations on every record. That is about 15 seconds against 10 minutes saved, and it keeps a human accountable for what enters the system of record.

**Rules instead of AI opinion.**
Qualification follows a written rubric, published inside the app, so identical calls get identical ratings. Missing information gets an honest label ("Raised but prospect deferred") instead of an invented answer. Ambiguous statements become a clarifying question for the next call.

**The SDR confirms the account up front.**
An optional company field suggests Account names live from the connected Salesforce org, so the record and the comparison use the CRM's own account name instead of a guess from the call.

**One call, one document.**
Early builds silently wrote five Firestore documents per analysis. I caught it by counting writes across controlled test cycles and fixed it by making every write idempotent on a client generated ID.

**Documentation is verified, not trusted.**
An earlier AI generated PRD misnamed two Salesforce fields, claimed a calculation that did not exist, and left out two fields that do. I caught it by having the AI audit the document against the code with quoted evidence.

## Known limitations

- The server holds one Salesforce connection at a time, shared by everyone using that server. A multi user version would store a connection per user.
- CloseDate is a fixed 90 day offset, not taken from the prospect's stated timeline.
- English only.
- Extraction can read an ambiguous sentence differently across runs. The comparison surfaces this as a "Clarify" question rather than a false alarm.
- The time savings baseline is experience based, pending a measured pilot.

## How to run it

Requirements:

1. Node.js and a Google Gemini API key
2. A Firebase project with Firestore and Google sign in enabled. Deploy `firestore.rules` and add your user ID under `workspaces/bantify-demo/members` so you can read and write records.
3. A Salesforce org with the custom fields above on the Opportunity object, plus a Connected App for OAuth with your callback URL

```bash
npm install
cp .env.example .env   # then fill in your values
npm run dev            # http://localhost:3000
```

`.env.example` lists every variable. Never commit `.env`.

**Deployment.** Runs on Render as a Node web service. Build: `npm install && npm run build`. Start: `NODE_ENV=production npx tsx server.ts`. Set the same variables as in `.env.example`, with `SF_REDIRECT_URI` pointing at the deployed callback. Add the deployed domain to the Salesforce Connected App's callback URLs and to Firebase's authorized domains.

## Authorship

Built with AI assisted development (Google AI Studio and Gemini, with Claude as engineering partner). The architecture, guardrail design, Salesforce schema, integration, debugging, testing method, and all product decisions are my own.

Munthha Shoaib · [munthhashoaib.com](https://munthhashoaib.com)

## License

Apache 2.0. See [LICENSE](LICENSE).
