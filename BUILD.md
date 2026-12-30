# Rebuild the paper

The [LaTeX source](paper.tex) uses the [official JMLR style](https://github.com/JmlrOrg/jmlr-style-file/blob/f413f638b407af76074813f8f88a82a7a5a81e9d/jmlr2e.sty) in preprint mode. This is an independent manuscript. The format implies no submission, acceptance or endorsement. Artifact v1.1.1 retypesets paper v1.0 with its mathematical content and statement numbering intact. The historical [Typst source](paper.typ) corresponds to the [earlier PDF](https://github.com/Myles-AI-Research/masked-order-audit/blob/v1.1.0/paper.pdf).

## From a clean checkout

Use Python 3.11 or newer in an isolated environment. Install [Tectonic](https://tectonic-typesetting.github.io/) on PATH. The tested engine was 0.17.0. Run the following from the repository root.

```sh
python -B check_files.py
python -m pip install -r requirements.txt
python -B fetch_style.py
python -B build.py --output rebuilt.pdf
python -B check_pdf.py rebuilt.pdf
python -B verify.py
```

The Python packages are only for PDF inspection. The released PDF can be inspected with `python -B check_pdf.py`. The last command checks the numerical rows of all three tables against the Python examples. It also runs the other [verification checks](README.md#reproduce-and-inspect).

The style is an external dependency. [fetch_style.py](fetch_style.py) downloads the pinned [jmlr2e.sty](https://raw.githubusercontent.com/JmlrOrg/jmlr-style-file/f413f638b407af76074813f8f88a82a7a5a81e9d/jmlr2e.sty) and verifies its SHA-256 before writing. It also checks an existing copy without overwriting it. For manual installation, place the unmodified file beside `paper.tex` and preserve LF line endings. The upstream revision is `f413f638b407af76074813f8f88a82a7a5a81e9d`. The SHA-256 is `a430a875d561235951800e4e21d2631e18ddf0b369646ec276f43ea5080f27c3`.

Tectonic may download TeX components on its first run. With a populated cache and the style in place, use `python -B build.py --cached --output rebuilt.pdf` offline. Running `python -B build.py` without an output option replaces `paper.pdf` after a successful build. The build uses temporary directories and defaults to a fixed `SOURCE_DATE_EPOCH` of 1797984000. Other TeX bundles, system settings or an explicit epoch may change the PDF bytes. Keep the original distribution for checksum verification.

Check the compiler messages and inspect every page, especially tables, formula breaks, citations and the ends of proofs. The automated PDF checks cover metadata, page size, text boundaries, fonts and page numbers. They do not validate the proofs.

The MIT notice in [STYLE-LICENSE](STYLE-LICENSE) covers the AI4Math 2.0 starter and build and inspection helpers. This project adapted the build timestamp for reproducibility. The upstream JMLR style retains its own notices and is obtained separately. See [attribution and licenses](README.md#attribution-and-licenses).
