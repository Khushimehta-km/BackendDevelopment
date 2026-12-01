# Experiment 01 — legacy repository reference

This directory preserves the location of the original `LAB/Exp1` entry.

The original repository tree stored `LAB/Exp1` as a Git submodule pointer (commit `88e4490cc3d10da64eacba00084f51679d698682`), but the parent repository does not contain a `.gitmodules` file with the submodule's remote URL. GitHub Actions therefore cannot initialize it, and the referenced commit is not available as a commit in this repository.

No experiment source files have been fabricated or discarded here. If the original submodule remote is recovered, its contents can be restored into this directory. This README keeps the experiment entry visible while allowing the main portfolio to be checked out and published.
