
## Workflows

* Broadly, the workflow should be as modular as possible [Programming Guidelines](./General-Programming-Guidelines-and-Standards)

* What follows is a list of high level "modules" of work. Each module is usually a script, function, or set of functions to achieve a specific tasks.
* Modules can be used by other modules, e.g., target checking is now used by HM/emulation and ABC-MCMC.

### Overview

[![](https://mermaid.ink/img/eyJjb2RlIjoiZ3JhcGggVERcbjBbMDogRGF0YSBDbGVhbmluZ11cbjFbMTogVGFyZ2V0IENoZWNrXVxuMlsyOiBBQkNdXG4zWzM6IEhNRV1cbjRbNDogSXQtQ29uXVxuNVs1OiBPdXRwdXQgQ2xlYW5dXG42WzY6IFZJRV1cbjdbNzogUGxvdF1cbjhbODogTGFyZ2UgRGF0YSBTdG9yYWdlXVxuOVs5OiBMYXJnZSBEYXRhIE91dHB1dCBDbGVhbl1cbjEwWzEwOiBPcHRpbV1cblxuMTAgLi0-IDI7XG4wIC0tPiAxIC0tPiAyICYgMyAtLT4gNCAtLT4gNSAtLT4gNiAmIDc7XG40IC4tPiA4IC4tPiA5IC4tPiA2ICYgNztcbiIsIm1lcm1haWQiOnsidGhlbWUiOiJkZWZhdWx0In0sInVwZGF0ZUVkaXRvciI6ZmFsc2UsImF1dG9TeW5jIjp0cnVlLCJ1cGRhdGVEaWFncmFtIjpmYWxzZX0)](https://mermaid-js.github.io/mermaid-live-editor/edit/##eyJjb2RlIjoiZ3JhcGggVERcbjBbMDogRGF0YSBDbGVhbmluZ11cbjFbMTogVGFyZ2V0IENoZWNrXVxuMlsyOiBBQkNdXG4zWzM6IEhNRV1cbjRbNDogSXQtQ29uXVxuNVs1OiBPdXRwdXQgQ2xlYW5dXG42WzY6IFZJRV1cbjdbNzogUGxvdF1cbjhbODogTGFyZ2UgRGF0YSBTdG9yYWdlXVxuOVs5OiBMYXJnZSBEYXRhIE91dHB1dCBDbGVhbl1cbjEwWzEwOiBPcHRpbV1cblxuMTAgLi0-IDI7XG4wIC0tPiAxIC0tPiAyICYgMyAtLT4gNCAtLT4gNSAtLT4gNiAmIDc7XG40IC4tPiA4IC4tPiA5IC4tPiA2ICYgNztcbiIsIm1lcm1haWQiOiJ7XG4gIFwidGhlbWVcIjogXCJkZWZhdWx0XCJcbn0iLCJ1cGRhdGVFZGl0b3IiOnRydWUsImF1dG9TeW5jIjp0cnVlLCJ1cGRhdGVEaWFncmFtIjpmYWxzZX0)

### Modules

0. Data Cleaning [Arminder, checked by Chris]
    * [Handover document from Arminder](./LMIC-R-scripts-and-data)
1. Target checking [Roel] - done. 
    * [`get.target.hits()`](./Targets-evaluation) : Target checking is now built into the core model object. [Checked by Rebecca]
    * [`hits_disaggregated()`](./Workflow@WhichTargetsHit) : Function to create the table identifying which targets were hit. [Rebecca, checked by Danny]
    * [`hits_combined()`](./Workflow@WhichTargetsHit) : Function to create the table identifying which targets were hit. [Rebecca, checked by Danny]
2. ABC-MCMC calibration [Chris, checked by Rebecca]
    * [`run.one.abc`](./Workflow@run.one.abc) - this is the core wrapper function around the tbvax model which is required to interface with the easyABC package. 
3. HM/Emulation based calibration **[Andy/Danny, to check: Rebecca]**
    * [`AutoEmulate.R`](./Model-Calibration-Emulation)
    * [Diagnostics for Emulation Results](./Diagnostics-for-Emulation-Results) 
4. Iterator-Concatenator [Rebecca, checked by Chris]
    * [`run_param_set()`](./Workflow@GenConcat) - the main concatenator-iterator, which cycles through sets of parameters, iteratively runs the model and concatenates the model output.
    1. High-volume results generation.
5. Output Cleaning [Rebecca, checked by Chris]
    * [`disaggregator()`](./Workflow@OutputCleaning) - takes the main concatenated_output file and splits it into various components
    * [`pathfinder()`](./Workflow@OutputCleaning) - Returns a list of relevant output and input paths for the country
    * [`agc()`](./Workflow@OutputCleaning) - Converts `age_from` and `age_thru` columns of the concatenated_output to `AgeGrp`
6. Vaccine Impact Estimation [Rebecca, checked by Danny]
    * [`vxie_pe()`](./Workflow@gen_Vximpact) - calculates point estimates of rate reductions (cases or deaths)
    * [`vxie_rcum()`](./Workflow@gen_Vximpact) - calculates cumulative averted numbers (treatments, cases or deaths)
    * [`gen_rate_reductions()`](./Workflow@gen_Vximpact) - calculates median and 95% UI for rate reductions (cases or deaths) by WHO region and income group
    * [`gen_averted_n()`](./Workflow@gen_Vximpact) - calculates median and 95% UI for cumulative averted numbers (treatments, cases or deaths) by WHO region and income group
7. Plotting
    * [Plotting process (baseline and vaccine)](./Workflow@plottingprocess) [Checked by Danny]   
      * [Plotting functions](./Workflow@plotting) [Rebecca, checked by Chris]
    * [Posterior analysis plots](./Workflow@Posterior-Analysis-Guide) [Danny, checked by Rebecca]
8. Large Data Storage (BigQuery DB) - move data off clusters to storage
9. Large Data Output Clean - process data _on remote DB_.