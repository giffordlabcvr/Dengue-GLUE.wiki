Dengue-GLUE makes use of GLUE's [[Alignment Tree]] data structure.

The alignment tree declaration statements for the project build are **[here](https://github.com/giffordlabcvr/Dengue-GLUE/tree/main/glue/alignmentTree)**.

To see the alignment hierarchy and constraining references:

```
GLUE> project dengue list alignment 
+====================+==================+===============================+
|        name        |   parent.name    |       refSequence.name        |
+====================+==================+===============================+
| AL_DENV_1          | -                | REF_MASTER_DENV1              |
| AL_DENV_1I         | AL_DENV_1        | REF_DENV_1I_KU509258          |
| AL_DENV_1II        | AL_DENV_1        | REF_DENV_1II_JQ922547         |
| AL_DENV_1III       | AL_DENV_1        | REF_DENV_1III_EU179860        |
| AL_DENV_1III_A     | AL_DENV_1III     | REF_DENV_1III_A_EU179860      |
```

(Only the first few lines of the result are shown).

* * * * * 