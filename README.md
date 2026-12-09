# CV805 Project

This project repairs parsed object boxes jointly and uses the repaired layout for
relation-aware composition during diffusion.

The [CVPR-format manuscript](paper/main.tex) is in the paper folder.
Build it from the paper folder with pdfLaTeX and BibTeX, or run

    latexmk -pdf main.tex

The styles come from the
[official CVPR 2027 Author Kit](https://github.com/cvpr-org/author-kit/tree/CVPR2027-v1).

## Inference and evaluation

- Scene input and joint repair: [example plan](example_plan.json) and
  [layout repair](layout_repair.py).
- Region-aware SDXL generation: [renderer](cv805_diffusion.py) and
  [runner](cv805_runner.py). The runner accepts cached plans or a separate
  live planner factory.
- Benchmark prompts, sample export, and official scoring:
  [T2I-CompBench instructions](third_party/t2i_compbench/README.md#final-report-evaluation).
- RTX 4090 timing: [latency setup](latency_notes.md#final-report-timing), with
  the dependency versions in [requirements-latency.txt](requirements-latency.txt).

The multi-agent parsing setup follows
[MCCD](https://openaccess.thecvf.com/content/CVPR2025/html/Li_MCCD_Multi-Agent_Collaboration-based_Compositional_Diffusion_for_Complex_Text-to-Image_Generation_CVPR_2025_paper.html).
