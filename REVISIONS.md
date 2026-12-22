# Revisions

Juzek, T. S., and Z. B. Ward (2025). *Why Does ChatGPT "Delve" So Much? Exploring the Sources of Lexical Overrepresentation in Large Language Models.* In *Proceedings of the 31st International Conference on Computational Linguistics (COLING 2025)*, pages 6397–6411.

This file lists the versions of the paper and what changed between them.

## Version 2 (December 2026)

Version 2 corrects the *description* of two measures, one interpretive remark, and one cross-reference. Computations, results, and conclusions are unchanged.

- **Section 5, Equation 1.** The equation now accurately gives the measure that was computed and is reported in Table 1, the mean entropy of the model's next-token distributions:

  $$H_{\text{p-w ent}} = -\frac{1}{N} \sum_{t=1}^{N} \sum_{w \in V} p_t(w) \ln p_t(w)$$

- **Section 5 and the caption of Table 1.** "Surprised" is replaced by "uncertain" in four places; "uncertain" is the more common term for this measure.

- **Section 6, Analysis and Results.** Version 1 wrongly described the exploratory model as a "logistic" model; it is now correctly described as a mixed-effects *linear* regression.

- **Section 6, Results.** In version 1, "The group variance was small (0.003)" was followed by "indicating that most of the variability in the ratings was due to the fixed effects". This inference was not accurate and has been removed: most of the variance in the ratings is residual.

- **Section 6.** The reference to the two example items now points to Appendix C (version 1: Appendix G).

- **Author footnote, page 1.** The code repository's address is now github.com/fsu-langcomp/delve (version 1: github.com/tjuzek/delve, which redirects to the new address).

- **Acknowledgments.** One sentence is added: "We also thank the readers who pointed out description and labeling errors in the original version of this paper."

## Version 1 (January 2025)

The version published in the COLING 2025 proceedings (ACL Anthology: 2025.coling-main.426).
