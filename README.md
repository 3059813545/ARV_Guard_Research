# ARV_Guard_Research

This repository contains a code-only snapshot of the research project from the server. Download and extract [`ARV_Guard_Research_Source_2026-12-22.zip`](ARV_Guard_Research_Source_2026-12-22.zip) to obtain the preserved source tree.

The archive includes 172 Python files, one shell script, three configuration files, the original RA-QBC V3 README, a source hash manifest, and a release audit. It excludes datasets and labels, prompts and generated responses, model and adapter weights, tokenizers, result outputs, logs, caches, and the server virtual environment.

The static audit reported 439 behavior-risk findings, including hard-coded paths and parameters, historical code paths, and set/random ordering. The source was retained unchanged; no experiments or runtime tests were run. Several scripts still refer to the original server's `/root/autodl-tmp/` layout.

The checked TabMWP evidence summary covers 600 tasks with 465 issued certificates. The checked financial run has 100 requests, while the current manuscript reports 321 financial questions; the matching 321-question code and run record have not been verified. This archive should not be described as reproducing every manuscript result.

The repository uses the MIT license. The license does not cover third-party datasets, model assets, or generated benchmark text.
