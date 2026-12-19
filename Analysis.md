`analyse` runs four [pi](https://github.com/badlogic/pi-mono) sessions per paper:
- core: question, claims, tags, summary;
- methods: methods and materials;
- measurements;
- context: limitations and relations.

Each session must read every page through `paperbank read`. A session that did not is rejected.
Coverage is checked against paperbank's own read log and against pi's tool-call log.

Code then verifies the output:
- every quote is located on its page (normalised for ligatures, hyphenation and dashes) and stored
  as `{page, start, end}`;
- claims, measurements, limitations and relations with no located quote are dropped;
- a measurement's value must appear in its quote;
- relations must point at a DOI in the registry reference list;
- items the agent itself answered "no" for in its verification step are dropped.

An analysis records its prompt and policy digests. `analyse --stale` finds the ones that a later
prompt or policy would judge differently.
