# ALICE  Deutschland
Last update: 20261204-2



Author list consisting of ALICE members affiliated with institutes and universities in Germany. Until December 3rd, 2026 the author list was published at the DPG website as "ALICE Germany", after that date it was changed to "ALICE Deutschland".



**Compilation:**

1. The author list is maintained in the file "DPG_format.tex" and it was compiled using the LaTeX style file "scdpg.cls" provided on the DPG website at the following link https://www.dpg-tagung.de/r25/infoclass.html?language=de

2. In case compilation fails due to lack of support for German language, install locally the following package:

   ```
   sudo apt-get install texlive-lang-german
   ```

3.  Finally, compile with:

    ```
    pdflatex DPG_format.tex
    ```

4. The final list is in the file "DPG_format.pdf"



**Submission to the DPG website:**

1. Create directly on the DPG website a dummy author list for "ALICE Deutschland" collaboration, merely to obtain the modification key for it (received via automatically generated email)
2. In the final version of file "DPG_format.tex" insert the line ```\scKey{...}``` somewhere **within** the ```\begin{scCollaboration}``` and ```\end{scCollaboration}```, and inject the modification key within curly braces
3. Update on the DPG website the dummy author list with "DPG_format.tex" edited as in Step 2 above &mdash;  go to the Abstract submission, and the relevant section to upload modified LaTeX file this way is entitled _"Alternative 1: Restore an already filled form"_
4. For any future update of "DPG_format.tex" follow the same procedure, just modification key will need to be updated



**Previous versions:**

Author lists used at the previous DPG meetings are tagged. For instance, to retrieve the version which was used in the DPG 2025 meeting in Cologne, clone this repository locally, and checkout the tag "DPG-2025":

```bash
$ git clone https://github.com/abilandz/ALICE_Germany ALICE_Germany
$ cd ALICE_Germany
$ git checkout "DPG-2025"
```

To see the list of all tags in this repository, execute in its top-level directory: **git tag**



**Other remarks:**

1. The author list of all ALICE members can be generated in LaTeX, pdf and few other formats and exported from this link: https://alice-glance.cern.ch/alice/membership/members/author_list.php
2. When sorting surnames alphabetically in the German language, the following rules apply (based on **DIN 5007 Variant 1** rule):
   + For compound surnames, the prefix is not used as the primary sorting key (Examples: "van Engelen" is sorted under "E", "La Pointe" under "P", "El Mard Bouziani" under "M" etc.)
   + Hyphenated prefixes are treated as part of the surname (Example: "Al-Turany" is sorted under "A", etc.)
   + Umlaut is not expanded when sorting and it is sorted immediately after the corresponding vowel (Example: "Hö..." is always sorted after "Ho...", etc.) 
3. In the online submission form for author list at the DPG website, "scharfes S" in the personal names cannot be used (neither the standard "\ss" nor "{\ss}" syntax in the LaTeX source code is accepted). Therefore, use only "ss" for "scharfes S" in the personal names (Example: use "Ungewiss" instead of "Ungewi\ss" or "Ungewi{\ss}"). On the other hand, the standard LaTeX syntax for "scharfes S" can be used for affiliations (Example: "Gie{\ss}en" compiled perfectly fine).     
