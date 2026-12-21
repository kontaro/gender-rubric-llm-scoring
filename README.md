# Automated rubric scoring of the gender perspective in course syllabi (n8n + LLM)

This repository contains the n8n workflow used in the article *Automated Rubric Scoring of the Gender Perspective in Science and Engineering Syllabi: A Human–LLM Agreement Study* (Moyano, Vallejo, Molina and Manzaneda, Universidad Católica del Norte, Chile).

The workflow reads course syllabi one at a time and sends each one to a large language model (Claude, through the Anthropic API) together with a gender-perspective rubric. For each criterion the model returns a level and the syllabus fields it reviewed, and it proposes one to three improvement suggestions. The total score, the percentage and the band (Inicial, Intermedio, Avanzado) are computed in code, not by the model. The tool is meant for rapid diagnosis and as input for the person responsible for the syllabus. It does not replace human judgement.

## Contents

| File | Description |
|---|---|
| `Evaluacion_programas_perspectiva_genero_v4.2_rubrica_v3.1_Claude.json` | n8n workflow (version 4.2, rubric v3.1) used for the runs reported in the article |
| `README.md` | This file |
| `LICENSE` | License terms |

## Requirements

An n8n instance (self-hosted or n8n Cloud) and an Anthropic API key. The runs reported in the article used Claude Sonnet 5.5 with high effort, structured outputs and prompt caching. A run over 30 syllabi took about 30 minutes and cost about USD 2.50.

## How to use

1. In n8n, open **Workflows → Import from file** and select the JSON file.
2. Create an n8n credential with your own Anthropic API key and assign it to the HTTP Request nodes that call the model. No API key is included in this repository.
3. Open node 06, where all run settings are defined, including `id_corrida` (run identifier), `repeticion` (repetition number) and `ejecutar_busqueda_bibliografica` (whether the optional bibliography branch runs).
4. [COMPLETAR: where the workflow reads the syllabi from and where it writes the results.]
5. Run the workflow. Each syllabus produces one row with the level per criterion, the reviewed fields, the score, the percentage, the band and the suggestions.

## Notes

The rubric embedded in the prompts is an institutional instrument of Universidad Católica del Norte that is currently under validation, and its descriptors are in Spanish. The license in this repository applies to the workflow; please contact the authors before reusing the rubric outside this workflow.

Outputs should always be reviewed by someone who knows the course before any changes are made to a syllabus.

## Citation

If you use this workflow, please cite the article
(Pendiente)
## Contact

Mauricio Moyano, Departamento de Ingeniería Industrial, Universidad Católica del Norte. mauricio.moyano@ucn.cl
