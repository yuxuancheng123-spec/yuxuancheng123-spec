# Hi, I’m Yuxuan Cheng

I study how AI governance requirements translate into software, how those implementations can fail, and where human judgment remains essential.

At FacesMarket, I work on consent and evidence for AI-generated faces and voices. I hold an M.A. in AI, Ethics and Society from the University of Hong Kong. My background in business psychology shapes how I think about the people who make and review these decisions.

[Portfolio](https://yuxuan-cheng-portfolio-next.vercel.app) · [中文研究介绍](https://github.com/yuxuancheng123-spec/china-aigc-compliance-evidence/blob/main/README.zh-CN.md) · [中文演示](https://yuxuancheng123-spec.github.io/ai-generated-actor-compliance/web/demo.zh.html)

## Selected work

### [China AIGC Legal-Clause-to-Control Framework](https://github.com/yuxuancheng123-spec/china-aigc-compliance-evidence)

Can a system tell whether an AI label is prominent enough just by detecting it? I mapped selected Chinese regulatory provisions to 12 executable controls and tested where the software should defer to a reviewer. An early version passed all 21 initial cases, yet five of 11 follow-up counterexamples exposed unexpected decisions.

[Explore the clauses](https://yuxuancheng123-spec.github.io/china-aigc-compliance-evidence/explorer/) · [Inspect the counterexamples](https://github.com/yuxuancheng123-spec/china-aigc-compliance-evidence/blob/main/examples/boundary-diagnostics.yml)

### [AI-Generated Actor Compliance Assessment](https://github.com/yuxuancheng123-spec/ai-generated-actor-compliance)

A performer agrees to voice a character. Does that permission extend to training a voice model? I built a bilingual prototype that lets reviewers compare a proposed use with the evidence on file. A separate FastAPI implementation shares the same 13 rules, with tests comparing both implementations on 600 generated inputs and additional examples.

[Try the review queue](https://yuxuancheng123-spec.github.io/ai-generated-actor-compliance/web/) · [Read the consistency tests](https://github.com/yuxuancheng123-spec/ai-generated-actor-compliance/blob/main/tests/test_engine_parity.py)
