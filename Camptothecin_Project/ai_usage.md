# AI use record

## Uses

ChatGPT assisted with dataset searches, drafting and debugging Python code, and improving scientific writing. Code assistance included integrating the notebook sections, creating the duplicate-symbol audit, and revising the exploratory interaction tests. Writing assistance included drafting and editing the report and repository documentation. The team developed the research question and analysis plan and contributed the original analysis sections.

## Verification

- The integrated analysis was run locally from the original matched project inputs. Regenerated IDs were checked against the shared 463 training IDs, and training and test IDs were verified to be disjoint.
- Ridge metrics and the paired bootstrap interval were checked against generated CSV outputs. Preprocessing for prediction was reviewed for fold-specific fitting. The inspected test set was reserved for evaluation of the fixed ridge models.
- The duplicate-symbol audit was checked against the original manifest. The five-gene interaction analysis was rerun using the proposal’s training-group size threshold.
- Reported results and figure captions were checked against notebook output. The team should review the final report, code, and AI record before submission and record any additional uses.

## Ethics and data

Inputs are public cancer cell-line measurements. We cite the data providers and describe associations as exploratory. The project results apply to the analyzed cell lines and do not establish performance in patients. The supplied repository materials exclude the large source data files. Check upstream reuse terms before redistribution.
