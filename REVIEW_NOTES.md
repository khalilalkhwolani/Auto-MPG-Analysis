# Review and handoff — 29 November 2026

## Completed
- Compared every file in the uploaded `lab14_outputs.zip` against the supplied extracted folders: all matched before modification.
- Organized the notebooks as `notebooks/Lab14.ipynb` and `notebooks/Lab15.ipynb`.
- Preserved the student's name and existing interpretations; did not invent team members, contributions or peer review.
- Added project-root-aware paths and replaced the mandatory Colab ZIP/upload workflow with direct use of the included folders.
- Added an assertion so a failed Lab 15 check stops execution instead of only displaying FAIL.
- Corrected the unsupported assertion that the supplied Lab 14 output proves the download date. The reported date is explicitly awaiting confirmation.
- Added an English README, dependency list and this handoff note.
- Executed all nonempty code cells in separate fresh Python/IPython processes: 14 in Lab 14 and 6 in Lab 15. Lab 15 was also run on the original supplied outputs before regeneration. All 12 checks passed.
- Checked working-directory handling from both the project root and `notebooks/`.
- Confirmed the raw data remain byte-identical and the regenerated cleaned and grouped CSV values match the originals.
- Inspected all three regenerated PNG figures for titles, axis labels and readable content.

## Verification method and limits
Execution used Python 3.14.3, pandas 3.0.5, NumPy 2.5.1, Matplotlib 3.11.2 and IPython 9.13.0. Cells ran in order through IPython, with newly captured outputs saved in the delivered notebooks. This was not an interactive Jupyter browser test; notebook execution packages could not be installed in this environment. JupyterLab is listed as the recommended viewer, but was not tested here. The student should still restart and run both notebooks in the intended submission environment.

Numerical outputs reproduce the supplied analysis. Figures were regenerated from the same data and plotting code; rendering may differ slightly from the originals because of software versions. Original uploads are retained in `_originals/` in the working folder, outside the submission ZIP.

## Still required before final course submission
- Confirm the dataset access date reported in the earlier discussion (29 November 2026).
- Confirm individual/group status and document actual member contributions and any required peer review.
- Repository: `https://github.com/khalilalkhwolani/Auto-MPG-Analysis`. Public visibility was requested by the owner during the GitHub handoff; no invitation is required to view a public repository.
- Review and practice the completed 12-slide PowerPoint in `presentation/Auto-MPG-Presentation-Juman-Mohammed.pptx`. Confirm the required presentation duration with the instructor.
- Include the course CLO mapping using the actual course wording. No CLO text was supplied.
- Check the actual course manual/rubric, including presentation duration. The notebook cites Lab 14 pp. 31–32 and Lab 15 pp. 33–34, but those pages were not supplied. Earlier statements about a ten-point rubric or timing are not independently verified.
- Have the student review and understand the English explanations and run the notebooks in the final environment.

The ZIP is an organized, executable review package, not proof that GitHub, presentation, teamwork or every rubric requirement has been completed.
