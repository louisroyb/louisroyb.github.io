---
hide:
  - navigation
  - toc
---

<div class="hero hero-xl" markdown>

![Louis Roy Byaruhanga](assets/images/profile.jpg){ .profile-photo }

<p class="hero-kicker">Louis Roy Byaruhanga · Geospatial Analyst · Munich</p>

<h1 class="hero-headline">From satellite pixels<br>to <em>land decisions.</em></h1>

<p class="hero-lede">I turn Earth Observation and SAR data into evidence people can act on: deforestation checks for EU supply chains, land-cover models, and maps that stand up to questions.</p>

[Download CV](assets/Louis_Roy_Byaruhanga_Resume_Oct_26.pdf){ .md-button .md-button--primary }
[Get in touch](#contact){ .md-button }

<p class="hero-links"><a href="mailto:byarus69@gmail.com">Email</a> · <a href="https://www.linkedin.com/in/louis-roy-byaruhanga-489a6997/">LinkedIn</a> · <a href="https://github.com/louisroyb">GitHub</a> · <a href="https://orcid.org/0009-0005-8474-3294">ORCID</a></p>

</div>

<nav class="section-nav"><a href="#work">Work</a><a href="#projects">Projects</a><a href="#how-i-work">How I work</a><a href="#experience">Experience</a><a href="#background">Background</a><a href="#contact">Contact</a></nav>

<div class="featured" markdown>

<span class="featured-kicker">Work · osapiens · Oct 2024 – present</span>

## EUDR Deforestation Monitoring { #work }

Under the EU Deforestation Regulation, operators placing commodities such as coffee, cocoa, palm oil, rubber, soy, beef, and wood on the EU market must prove their supply chains are deforestation-free. My day-to-day at osapiens is making sure the satellite evidence behind those claims actually holds up.

<div class="commodity-grid" markdown>

<div class="commodity-card" markdown>
![Smallholder coffee gardens along forest edges, East Africa](assets/images/commodities/coffee.jpg)
<div class="caption">Smallholder coffee gardens along forest edges, East Africa</div>
</div>

<div class="commodity-card" markdown>
![Industrial oil palm estates and remaining canopy, Southeast Asia](assets/images/commodities/palm-oil.jpg)
<div class="caption">Industrial oil palm estates and remaining canopy, Southeast Asia</div>
</div>

<div class="commodity-card" markdown>
![Rubber and oil palm plantations meeting remaining forest, south Krabi, Thailand](assets/images/commodities/rubber-palm-krabi.jpg)
<div class="caption">Rubber and oil palm meeting remaining forest, south Krabi, Thailand</div>
</div>

</div>

<div class="image-credits" markdown>
Krabi photo by [Peter Prokosch / GRID-Arendal](https://www.grida.no/resources/3058), licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
</div>

<div class="case-study" markdown>

<div class="case-study-block" markdown>
**The problem.** Automated deforestation models flag thousands of supplier plots as potentially non-compliant. Many of those flags are real; many are false positives driven by cloud shadow, seasonal change, agroforestry structure, or regrowth being misread as loss. Every flag that goes out the door has to stand up to a customer and, eventually, to a regulator.
</div>

<div class="case-study-block" markdown>
**What I do.** I interpret multi-temporal Sentinel-2, PlanetScope, and very-high-resolution imagery in QGIS, ArcGIS Pro, and Google Earth Engine to review model outputs plot by plot. I triage false positives, spot spatial inconsistencies, and provide land-use labels that feed back into model performance across biomes and production systems. I also work directly with customers on flagged non-compliant plots — explaining what the imagery actually shows, what next steps are available, and bringing their feedback back into the monitoring workflow.
</div>

<div class="case-study-block" markdown>
**Why it matters.** Deforestation monitoring is only as credible as the imagery underneath it and the human review on top of it. Getting that review right is what turns an EO pipeline into evidence a trader, a regulator, or a court can act on.
</div>

</div>

</div>

## Selected projects { #projects }

<div class="q-grid" markdown>

<a class="q-card" href="projects/uavsar-polinsar-forest-height/">
<img src="assets/images/SAR.png" alt="Forest height map from UAVSAR PolInSAR">
<span class="tag"><span class="q-num">01</span> SAR / PolInSAR</span>
<strong>How tall is the forest in Gabon's Pongara National Park?</strong>
<span class="q-desc">Canopy height from airborne UAVSAR data with the RVoG model and the Kapok library.</span>
</a>

<a class="q-card" href="projects/informal-settlement-mapping/">
<img src="assets/images/slums-mumbai-prediction.jpg" alt="Satellite tile, ground truth and predicted slum mask">
<span class="tag"><span class="q-num">02</span> Deep learning / Segmentation</span>
<strong>Can a model trained on Mumbai find informal settlements in Kabul?</strong>
<span class="q-desc">DeepLabV3+ and multi-stage transfer learning, tested on Kabul and Kampala.</span>
</a>

<a class="q-card" href="projects/ai4eo-nighttime-lights-europe/">
<img src="assets/images/ai4eo/nighttime-lights-europe.jpg" alt="Nighttime light trends across Europe">
<span class="tag"><span class="q-num">03</span> Google Earth Engine / Time series</span>
<strong>Which European cities are getting brighter at night?</strong>
<span class="q-desc">Per-pixel trends in the DMSP-OLS nighttime lights archive.</span>
</a>

<a class="q-card" href="projects/ai4eo-eurosat-torchgeo/">
<img src="assets/images/ai4eo/eurosat-torchgeo.jpg" alt="EuroSAT land-cover classes">
<span class="tag"><span class="q-num">04</span> TorchGeo / Multispectral</span>
<strong>How well can 13 Sentinel-2 bands classify land cover?</strong>
<span class="q-desc">ResNet-18 with Sentinel-2 pre-trained weights: 96.5% accuracy.</span>
</a>

</div>

[See all projects →](projects/){ .md-button }

## How I work { #how-i-work }

<div class="steps" markdown>

<div class="step" markdown>
<span class="step-n">01</span>
**Find the right imagery**

Pick the sensor, date and resolution that can actually answer the question: Sentinel-1/2, Landsat, PlanetScope or very-high-resolution scenes.
</div>

<div class="step" markdown>
<span class="step-n">02</span>
**Prepare and harmonise**

Calibration, speckle filtering, cloud masking, reprojection and stacking, so every layer lines up and can be compared.
</div>

<div class="step" markdown>
<span class="step-n">03</span>
**Model, then verify**

Classical ML or deep learning where it helps, and always a human check of the output: false positives, edge cases, spatial consistency.
</div>

<div class="step" markdown>
<span class="step-n">04</span>
**Explain the result**

Maps, case reports and briefings that customers, government agencies and communities can follow and act on.
</div>

</div>

## Experience { #experience }

<div class="timeline compact" markdown>

<div class="timeline-entry" markdown>
**Geospatial Analyst (Working Student)** · osapiens Holding GmbH  
*Oct 2024 – present · Munich*  
EUDR deforestation monitoring: multi-temporal image interpretation, model QA, customer support on flagged plots.
</div>

<div class="timeline-entry" markdown>
**Student Research Assistant** · TUM Chair of Real Estate Development  
*Nov 2025 – present · Munich*  
Walkability scoring on 1 km grids and the urban Carbon Atlas for Germany.
</div>

<div class="timeline-entry" markdown>
**Valuation Surveyor** · Uganda Electricity Transmission Company (UETCL)  
*Jul 2021 – Jul 2023 · Kampala*  
GIS land-suitability analysis for solar PV and transmission; supervised 8 consultants.
</div>

<div class="timeline-entry" markdown>
**Land Acquisition Officer** · Uganda National Roads Authority (UNRA)  
*Mar 2017 – Jun 2021 · Kampala*  
GIS for valuation and strip maps; compensation for 5,000+ project-affected persons; 150+ grievances resolved.
</div>

</div>

[Full experience →](experience/){ .md-button }

## Background { #background }

<div class="bg-grid" markdown>

<div markdown>
**M.Sc. Land Management and Geospatial Science**  
Technical University of Munich · 2023 – 2026 · grade 1.5
</div>

<div markdown>
**Master of Business Administration**  
Diponegoro University · 2023 · First Class
</div>

<div markdown>
**PGD Project Planning and Management**  
Uganda Management Institute · 2020 · Valedictorian
</div>

<div markdown>
**B.Sc. Land Economics**  
Makerere University · 2017 · Dean's List
</div>

</div>

<div class="about-section" markdown>

<div class="about-text" markdown>

### About me

I'm a geospatial analyst and land economist based in Munich. Before moving into Earth Observation I spent six years on Uganda's national road and power-transmission projects, handling valuation, land acquisition and grievance management for communities affected by infrastructure. That ground-level experience shapes how I read satellite data: every flagged pixel is someone's land.

**Memberships:** RICS Associate · RICS Accredited Mediator · Institution of Surveyors of Uganda · International Right of Way Association  
**Languages:** English (native) · German (A2)

</div>

<div class="about-image" markdown>

![Louis Roy Byaruhanga](assets/images/about.jpg)

</div>

</div>

## Skills

<div class="skills-grid" markdown>

<div markdown>
**Earth Observation & SAR**

Sentinel-1 preprocessing and change detection in SNAP · PolSAR/PolInSAR · multi-temporal optical interpretation · QA of model outputs
</div>

<div markdown>
**Programming & machine learning**

Python (GDAL, rasterio, GeoPandas) · scikit-learn, XGBoost · PyTorch, Lightning, TorchGeo · Google Earth Engine
</div>

<div markdown>
**GIS & land administration**

QGIS, ArcGIS Pro, PostgreSQL · valuation, land acquisition and resettlement · reporting to agencies and communities
</div>

</div>

<div class="contact-band" markdown>

## Let's talk { #contact }

Working on deforestation monitoring, land-use mapping or EUDR compliance? I'm happy to hear about roles, collaborations and projects.

[Email me](mailto:byarus69@gmail.com){ .md-button .md-button--primary }
[LinkedIn](https://www.linkedin.com/in/louis-roy-byaruhanga-489a6997/){ .md-button }
[GitHub](https://github.com/louisroyb){ .md-button }

</div>
