STAFF NOW — QUORA WRITING WORKSPACE

PURPOSE
A standalone workspace focused only on Quora question research and answer drafting. It does not include the Facebook or blog-comment interfaces.

WORKFLOW
1. Claim a shared keyword using the existing Supabase RPC functions.
2. Generate Quora-focused Google search queries for that keyword.
3. Open search results and manually assess question relevance and whether the question is still suitable to answer.
4. Paste the Quora question URL and question text, plus optional answer angle and verified business context.
5. Generate a prompt and copy it into ChatGPT or Gemini.
6. Review accuracy, relevance, transparency and Quora policy compliance; publish manually.

FILES
- index.html: Quora-only app; includes all 337 keywords in its KEYWORDS array.
- config.js: Existing browser-safe Supabase URL and publishable key.
- keywords.json: Full keyword backup.
- opportunities.json: Preserved 20 opportunity records.
- source-research.tsv: Preserved research data.
- supabase_schema_seed.sql: Reference copy of the existing schema.

DEPLOYMENT
Upload index.html and config.js together in the same directory. Other files are retained as project data/backup.

SUPABASE
Uses the existing project and existing forum_keyword_stats and claim_forum_keyword RPCs for shared keyword claims. The keyword inventory remains embedded in index.html; Supabase stores claim records. No schema migration is required. Do not truncate or delete existing claim records, and do not rerun the SQL just for this interface.

LIMITATIONS
The app creates Google queries and AI prompts; it does not scrape Quora, automatically verify question status, or publish answers. ChatGPT/Gemini buttons require manual copy and paste. Do not fabricate experience or claims, spam questions, or add links solely for backlinks. Disclose relevant affiliations where appropriate and follow Quora policies.
