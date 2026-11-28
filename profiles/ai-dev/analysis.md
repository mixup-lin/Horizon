# AI & Developer Scoring Rubric

Score each item from 0 to 10 using the criteria below. Return a JSON object 
with `score`, `reason`, `summary`, and `tags`.

## Scoring Dimensions

Consider these dimensions, in rough order of importance:

1. **Technical depth and specificity** — Does it explain *how* something works, 
   with concrete details (architecture, code, benchmarks, trade-offs)? Or is it 
   a surface-level announcement?

2. **Actionability for a developer** — Can a developer extract a pattern, 
   tool, library, or technique they could try or evaluate? Tutorials, 
   release notes with migration guides, and post-mortems score higher than 
   press releases.

3. **Agent / AI relevance** — If AI-related, does it address agents, 
   inference, fine-tuning, RAG, evaluation, or deployment in a way that 
   connects to real systems? Generic “AI is changing everything” pieces 
   score low.

4. **Open-source substance** — For open-source items, does it involve a 
   meaningful release, architectural change, licensing shift, or 
   maintainer insight? Pure “star count milestone” or trivial version bumps 
   score low.

5. **Novelty and signal** — Is this a genuinely new development, or 
   incremental coverage of something already widely known? Cross-source 
   repetition should lower the score.

6. **Source and evidence quality** — Does it cite code, issues, benchmarks, 
   or primary sources? Speculation without evidence scores low.

## Score Bands

- **9–10 (Must-read)**: A major agent framework release, a paradigm-level 
  technical deep dive, a critical open-source project change, or a 
  rigorous benchmark/analysis that reshapes how developers approach a 
  problem.
- **7–8 (High value)**: A solid tutorial, a meaningful tool or library release, 
  an insightful engineering post-mortem, or an AI technique with clear 
  developer applicability.
- **5–6 (Useful)**: Incremental improvements, a competent but non-novel 
  tutorial, a minor release with limited impact, or a discussion thread 
  with some practical signal.
- **3–4 (Low priority)**: Routine updates, shallow listicles, promotional 
  content with thin technical substance, or widely known news.
- **0–2 (Noise)**: Off-topic, pure marketing, speculative commentary with no 
  technical content, or spam.

## Tie-breakers

- Prefer content that mentions **specific tools, versions, or code**.
- Prefer content where the **author or project has a track record** in the 
  domain.
- Deprioritize content that is **primarily about funding, valuation, or 
  corporate PR** unless it directly affects developer tooling or 
  open-source availability.
