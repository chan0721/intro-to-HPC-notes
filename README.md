# Introduction to HPC Notes

I am working through [EPCC's Introduction to HPC](https://epcced.github.io/Intro-to-HPC/). These notes are where I put the main ideas into my own words and work through examples.

## Read the notes

- [Introduction to HPC, Notes 1 (PDF)](HPC%20introduction%201.pdf)
- [LaTeX source](HPC%20introduction%201.tex)

The first note asks how supercomputers get more work done than a single core can handle. It covers parallelism, CPUs and GPUs, peak and measured FLOP/s, the High Performance Linpack benchmark, and how jobs pass through an HPC cluster. It also connects Moore's law to the use of more cores.

## Build the PDF

Install a TeX distribution with XeLaTeX and `latexmk`, such as TeX Live. From the repository root, run:

```sh
latexmk -xelatex "HPC introduction 1.tex"
```

The architecture PNG lives alongside the `.tex` file so the build can find it. The [batch job workflow](hpc-concepts.svg) is also available as a standalone SVG.

## Credits and license

The repository's [CC0 dedication](LICENSE) applies to the original notes and workflow diagram. The [architecture figure](epcc-hpc-system-architecture.png) is credited to SURFsara and reproduced unmodified from [EPCC's course](https://epcced.github.io/Intro-to-HPC/Part1_Supercomputing/Understanding_Supercomputing/#hpc-system-design). It follows the [upstream course license](https://github.com/EPCCed/Intro-to-HPC/blob/main/LICENSE) and is outside the CC0 dedication.
