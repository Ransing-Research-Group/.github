# Ransing Research Group

**Computational engineering · Scientific machine learning · Industrial AI**

**[Dr Rajesh S. Ransing FICME](https://www.swansea.ac.uk/staff/r.s.ransing/)**  
Associate Professor in Mechanical Engineering, Swansea University, Wales · [ORCID](https://orcid.org/0000-0003-4848-4545)

Dr Ransing is a Fellow of the [Institute of Cast Metals Engineers](https://www.icme.org.uk/) and a former [Royal Academy of Engineering Industrial Fellow](https://raeng.org.uk/programmes-and-prizes/programmes/meet-the-researchers/dr-rajesh-ransing/).

**Editor-in-Chief from 1 January 2027** · *[International Journal of Numerical Methods for Heat & Fluid Flow](https://www.emerald.com/hff)* (HFF)

[Research software](#research-software) · [PhD study and collaboration](#phd-study-and-collaboration) · [Industrial consultancy](#industrial-consultancy)

## Research

In scientific machine learning, physical laws, numerical simulations or experimental data guide how researchers train and test predictive models. The group uses **graph neural networks** to predict particle motion in fluids. In manufacturing, **7Epsilon** combines machine learning with production data and engineering knowledge to identify possible causes of defects and guide process trials.

### CO₂ heat pumps and ejectors

Rajesh Ransing and **Brian Sagini** are co-inventors of a transcritical CO₂ heat pump that incorporates an ejector for industrial heating and cooling. Sagini contributed to the invention during his MSc in Mechanical Engineering at Swansea University.

Swansea University applied for UK patent protection in September 2025 ([*Transcritical CO₂ Heat Pump*, GB2515031.9](https://www.swansea.ac.uk/media/October-ESTEEM-Newsletter.pdf#page=7)).

**Under review at HFF** · *Supersonic heat addition in a recuperated CO₂ ejector heat pump: numerical assessment of industrial heating and cooling*

<details>
<summary>Thermodynamic background · Thermal irreversibility demystified</summary>

- Ransing, R. S. (2023). [Thermal irreversibility demystified](https://doi.org/10.1108/HFF-02-2022-0079). *International Journal of Numerical Methods for Heat & Fluid Flow*, **33**(2), 682–711. [Accepted manuscript](https://cronfa.swansea.ac.uk/Record/cronfa60760)

</details>

### Particle-based deep learning

**Philip Pe** and Rajesh Ransing developed the Particle Trickle Release algorithm to prescribe inlet velocity in a graph neural network simulator. When they held the inflow constant and represented a continuous wall with particles, the simulator predicted lower velocities near the wall.

The group welcomes collaborators interested in predicting interatomic forces in **molecular dynamics** and wall loads during **liquid sloshing** in partially filled tanks.

<details>
<summary>Two HFF papers on inlet velocity and near-wall flow</summary>

- Pe, P. and Ransing, R. S. (2025). [Graph network simulators (GNS) for modelling particle-based fluid flow with a given inlet velocity](https://doi.org/10.1108/HFF-10-2024-0800). *International Journal of Numerical Methods for Heat & Fluid Flow*, **35**(9), 3053–3079. [Accepted manuscript](https://cronfa.swansea.ac.uk/Record/cronfa69333)
- Pe, P. and Ransing, R. S. (2026). [Near-wall behaviour of particle trickle release graph network simulators (PTR-GNS) in out-of-distribution geometries](https://doi.org/10.1108/HFF-01-2026-0097). *International Journal of Numerical Methods for Heat & Fluid Flow*, **36**(12), 5009–5040. [Accepted manuscript](https://cronfa.swansea.ac.uk/Record/cronfa72479)

</details>

### 7Epsilon and manufacturing process optimisation

Why does a casting defect recur when every recorded process setting is within tolerance? Dr Ransing and his collaborators investigate interactions between process variables and use failure mode and effects analysis (FMEA) to guide corrective action.

- **Meghana Ransing** examined how a foundry used 7Epsilon to investigate defects and select corrective actions.
- **Cinzia Giannetti** developed methods for selecting process variables and quantifying uncertainty in operating limits.
- **Raed Batbooti** developed a method for estimating the effects of process changes when measurements are missing.
- **Meshari Al-Ebrahim** used scalable random forests to identify combinations of settings for production trials.
- **Philip Pe** and colleagues explored how GPT-4o could use existing FMEA records to describe what each process step and work element should achieve.

<details>
<summary>Six publications on process optimisation and FMEA</summary>

- Pe, P., Ransing, M., Parkhi, A., Kanakana-Katumba, G. and Ransing, R. S. (2026). [GPT-4o assisted generation of PFMEA process step & process work element functions](https://doi.org/10.1063/5.0323229). *AIP Conference Proceedings*, **3416**(1), 080002. [ICSSM 2024, Cape Town, South Africa](https://icssmconf.com/wp-content/uploads/2025/02/ICSSM-2024-Programme-Abstract-Book-np.pdf#page=53)
- Al-Ebrahim, M. A. and Ransing, R. S. (2026). [A scalable random forest (SRF) approach for non-linear predictive modelling using small manufacturing datasets](https://doi.org/10.1007/s10845-026-02834-2). *Journal of Intelligent Manufacturing*. Published online 1 June 2026. [Open access](https://cronfa.swansea.ac.uk/Record/cronfa71470)
- Batbooti, R. S. and Ransing, R. S. (2023). [A novel imputation based predictive algorithm for reducing common cause variation from small and mixed datasets with missing values](https://doi.org/10.1016/j.cie.2023.109230). *Computers & Industrial Engineering*, **179**, 109230. [Open access](https://cronfa.swansea.ac.uk/Record/cronfa63117)
- Giannetti, C. and Ransing, R. S. (2016). [Risk based uncertainty quantification to improve robustness of manufacturing operations](https://doi.org/10.1016/j.cie.2016.08.002). *Computers & Industrial Engineering*, **101**, 70–80. [Open access](https://cronfa.swansea.ac.uk/Record/cronfa29528)
- Giannetti, C., Ransing, R. S., Ransing, M. R., Bould, D. C., Gethin, D. T. and Sienz, J. (2014). [A novel variable selection approach based on co-linearity index to discover optimal process settings by analysing mixed data](https://doi.org/10.1016/j.cie.2014.03.017). *Computers & Industrial Engineering*, **72**, 217–229.
- Ransing, M. R. and Ransing, R. S. (2014). [“If Only My Foundry Knew What it Knows ...”: A 7Epsilon Perspective on Root Cause Analysis and Corrective Action Plans for ISO9001:2008](https://cronfa.swan.ac.uk/Record/cronfa24537). *Annual Technical Conference on Investment Casting*, Covington, Kentucky, 5–8 October.

</details>

## Research software

The group plans to publish open-source research software with versioned releases, worked examples and reference results.

| Planned release | Results to reproduce |
| --- | --- |
| CO₂ heat pump model (MATLAB) | Heating performance at a fixed cooling duty |
| Graph network simulator | Inlet flow and near-wall velocity profiles |
| Scalable random forests | Operating ranges from small manufacturing datasets |

## Industrial research and training

In 1995, Dr Ransing, M. N. Srinivasan and R. W. Lewis published a study on [diagnosing casting defects](https://doi.org/10.1007/BF00123674). In 2026, Dr Ransing and [his former doctoral student Meshari Al-Ebrahim](https://cronfa.swansea.ac.uk/Record/cronfa59728) showed how to [select process changes for trials](https://doi.org/10.1007/s10845-026-02834-2). Both studies appeared in the *Journal of Intelligent Manufacturing*, 31 years apart.

In 2013, Meghana and Rajesh Ransing trained more than 150 foundry engineers across the UK, continental Europe and India. Their [investment casting study](https://cronfa.swan.ac.uk/Record/cronfa24537) reports fewer defective castings after the foundry applied 7Epsilon. The [Royal Academy of Engineering case study](https://raeng.org.uk/programmes-and-prizes/programmes/meet-the-researchers/dr-rajesh-ransing/) describes subsequent work on production losses in foundries producing turbocharger components.

## PhD study and collaboration

**Prospective PhD students** are welcome to [email Dr Ransing](mailto:r.s.ransing@swansea.ac.uk?subject=PhD%20research%20enquiry) with a research question, a proposed way to test it and a brief account of their modelling, programming or experimental experience.

[Mechanical Engineering PhD](https://www.swansea.ac.uk/postgraduate/research/aerospace-civil-electrical-mechanical-engineering/mechanical/phd-mphil-mechanical-engineering/) · [How to apply](https://www.swansea.ac.uk/postgraduate/research/apply/) · [Research scholarships](https://www.swansea.ac.uk/postgraduate/scholarships/research/)

**International research groups and industrial partners** can [contact Dr Ransing at Swansea](mailto:r.s.ransing@swansea.ac.uk?subject=Research%20partnership) about joint experiments, independent tests of computational models and industry-sponsored doctorates. Further information is available on the [Zienkiewicz Institute’s research partnerships page](https://zienkiewicz.institute/enterprise-partnerships-innovation-in-modelling-data-and-ai/).

## Academic and editorial service

Dr Ransing and Dr Mukondeleli Grace Kanakana-Katumba co-chaired the first two editions of the International Conference on Smart and Sustainable Manufacturing in South Africa, held in [Cape Town (2024)](https://icssmconf.com/wp-content/uploads/2025/02/ICSSM-2024-Programme-Abstract-Book-np.pdf#page=10) and [Kempton Park, Gauteng (2026)](https://icssmconf.com/home-2/committees/).

The [inaugural conference](https://icssmconf.com/wp-content/uploads/2025/02/ICSSM-2024-Programme-Abstract-Book-np.pdf#page=6) drew contributions from 13 countries. It followed two years of research exchanges on FMEA between Swansea University, the University of South Africa and Tshwane University of Technology.

Please direct manuscript and peer-review enquiries to the [HFF editorial office](https://www.emerald.com/hff/pages/editorial-board).

## Industrial consultancy

Dr Ransing is Chairman of [p-matrix Ltd](https://www.p-matrix.co.uk/), which is developing **7Epsilon AI** to help engineers decide when lessons from previously approved work apply to a new problem.

Its six workflows can be used separately or together.

1. **Concept and design specification** — define functions, requirements, constraints and verification needs.
2. **Product design FMEA** — identify how a product might fail and what to check.
3. **Process-system design FMEA** — assess risks in the design of a manufacturing system.
4. **Process FMEA** — examine potential failures and controls at each process step.
5. **Change-impact assessment** — check how a change affects designs, processes and the evidence supporting them.
6. **Root cause investigation** — weigh possible causes and decide what to test next.

Engineers remain responsible for reviewing the evidence and making decisions.

For recurring defects, Dr Ransing can help your team compare production runs and design a trial to distinguish between possible causes.

[Request a call through p-matrix Ltd](mailto:info@p-matrix.co.uk?subject=Industrial%20consultancy%20enquiry%20for%20Dr%20Ransing) or [use the contact form](https://www.p-matrix.co.uk/company-pages/contact) with a brief, non-confidential description of the problem.
