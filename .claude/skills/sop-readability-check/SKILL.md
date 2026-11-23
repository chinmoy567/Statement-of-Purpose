---
name: sop-readability-check
description: Measurable readability checks for an SOP draft, using simple counts.
---

# Readability check

Measure:
- Total words vs. the limit
- Average sentence length (target 12-22), longest sentences (flag over 35)
- Share of passive sentences (target under 15%)
- Words of 3+ syllables that have simpler alternatives
- Repeated words in nearby sentences, repeated sentence starters ("I" more than twice in a row)
- Paragraph length (flag over about 150 words)

A quick count can be done with a shell or Python one-liner over the draft file (split on `. ? !`). Report numbers plus the quoted worst sentences, then recommend fixes. Numbers guide, but the final test is reading aloud.
