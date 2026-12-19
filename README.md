# chetan gorantla

full-stack and distributed systems engineer studying computer science at ut austin, class of 2028. i build backends and data pipelines, and i teach system design as engineering chair at texas convergent.

[linkedin](https://linkedin.com/in/chetangorantla) · [email](mailto:chetangorantla7@gmail.com)

## experience

| where | role | what i did |
|---|---|---|
| **capital one** · 2026 | software engineering intern | built go/dynamodb apis and a self-service release workflow that cut release time per change from 3 hours to 6 minutes. 15 engineers use it. |
| **jpmorgan chase** · 2023 | software engineering intern | redesigned cassandra tables around the app's queries for 2× read throughput on 10m records, and moved 100+ gb of legacy data to s3 with a resumable java pipeline. |
| **family dollar** · 2026 – now | tech lead, via texas convergent | leading out-of-stock shelf detection and pinpad skimmer detection with their cio. time to identify a skimmer went from about 3 days to about 7 hours. |
| **texas convergent** · 2026 – now | engineering chair | teach system design and cloud architecture to 100+ engineers, and built the member portal used by 700+ applicants. |

## projects

| project | what it does | stack | result |
|---|---|---|---|
| [**streamcombiner**](https://github.com/ChetanGorantla/StreamCombiner) | joins ad clicks to impressions exactly once over kafka, s3 and dynamodb, with a deterministic c++ core that survives crashes without double-billing. | c++, go, kafka, redis, s3, dynamodb | in progress · 200/200 crash replays byte-identical |
| [**ontology**](https://github.com/ChetanGorantla/Ontology) | builds a knowledge graph from a team's pdfs, github and slack, and answers questions with checked citations. | typescript, next.js, supabase | winner, best use of gemini (200+ teams) |
| [**jimmysimulation**](https://github.com/ChetanGorantla/jimmysimulation) | evacuation simulator where llama 3.1 chooses routes, with monte carlo trials distributed across kafka workers. | python, fastapi, react, kafka | nvidia hackathon |
| [**stormops console**](https://github.com/ChetanGorantla/StormOps-Console) | multi-agent risk analysis for power grids in severe weather, grounded in real utility protocols. | python, fastapi, next.js, faiss | texas venture group hackathon |
| [**coffeechat**](https://github.com/ChetanGorantla/CoffeeChat) | rag pipeline on palantir foundry that turns student org websites and flyers into a chatbot, essay reviser and calendar invites. | typescript, next.js, python, supabase, foundry | 3rd place, palantir hackathon |
| [**redact**](https://github.com/ChetanGorantla/redact) | reads text from screenshots with ocr and scores how likely it is to be a scam. | typescript, next.js | 4th place, akashml hackathon |
| [**diagrammr**](https://github.com/bmp0404/momentumHackathon) | renders a repo's commit history and generates an architecture diagram for any commit. | javascript, react, node.js, express | momentum hackathon |
| [**detectfx**](https://github.com/ChetanGorantla/DetectFX) | identifies which of 13 guitar effects are on a recording and recreates the tone with custom dsp. | python, fastapi, react, supabase, gcp | solo project |

## stack

go, c/c++, java, python, typescript · aws, gcp · postgres, cassandra, kafka, redis
