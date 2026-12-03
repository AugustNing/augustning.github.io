---
layout: home
---

<div align="center" style="text-align: center">
	<div class="circular-portrait" align="center">
		<img src="{{ site.profile_photo_filepath }}" alt="August Ning"/>
	</div>
	<br>
	<br>
	<div style="display: inline-block; text-align: center;">
		Email: {{site.email}} | <a href="{{ site.cv_filepath }}">CV</a>
	</div>
</div>

***

I am a postdoc at EPFL working with [Prof. Babak Falsafi](https://parsa.epfl.ch/~falsafi/), [PARSA](https://parsa.epfl.ch/), and [EcoCloud](https://ecocloud.epfl.ch/). I am also an [Open Compute Project Data Center Efficiency Metrics workstream](https://www.opencompute.org/community/sustainability/) member.

I received my PhD from Princeton University where I was advised by [Prof. David Wentzlaff](https://princeton.edu/~wentzlaf/) in the [Princeton Parallel Group](https://parallel.princeton.edu/). I was supported by Princeton's Gordon Y. S. Wu Fellowship and the NSF Graduate Research Fellowship Program. I spent summer 2023 interning at AMD Research working with Yasuko Eckert.

<p><mark style="color:white;background:#788365!important">2026/2027: I am on the job market looking for academic and industry research positions!</mark></p>



<!-- I did my undergrad at Duke in Electrical and Computer Engineering. I was advised by [Prof. Krishnendu Chakrabarty](https://search.asu.edu/profile/4669916) and his graduate students and conducted research on VLSI testing. -->

***

### **News**

* Nov 2026 - Serving on the ISCA 2027 Light PC
* Nov 2026 - Speaking at the [The Future of Sustainable Computing
Symposium](https://thefutureofsuscomp2026.h-its.org/) at HITS
* Nov 2026 - Attending MICRO 2026! I am presenting at the Job Candidate Showcase and Sustainability workshop
* Sep 2026 - I am co-teaching [CS 471 Advanced Multiprocessor Architecture](https://parsa.epfl.ch/course-info/cs471/) with Prof. Babak Falsafi
* Aug 2026 - I am serving as the Web Chair for ISCA 2027.
* Jul 2026 - One paper accepted at MICRO 2026!
* Jun 2026 - Two papers accepted at HotInfra 2026 (@ ISCA 2026)!
* May 2026 - Serving on the HotCarbon 2026 PC
* Apr 2026 - Presenting "Fan, PSU, and Idle Power in Air-Cooled/Liquid-Cooled Servers" at 2026 OCP EMEA Summit and SC4RC 2026
* Mar 2026 - Co-PI on an Swiss AI Initiative small grant studying  
"Model-System Insights for Hardware Efficient LLM Inference"
* Mar 2026 - Serving on the MICRO 2026 PC
* Mar 2026 - I will give a talk/panel at CMU's Critical Technology Initiative and attend ASPLOS 2026
* Feb 2026 - I am teaching [CS 728 Topics on Datacenter Design](https://parsa.epfl.ch/course-info/cs728/)
* Nov 2025 - Serving on the ISCA 2026 PC
* Oct 2025 - SPAD preprint now on Arxiv
* Sep 2025 - Started at EPFL!

***

### **Research Interests**
My research focuses on computer architecture and systems under (very broadly defined) economics constraints. I am interested in how factors such as semiconductor manufacturing, economic trends, and policies/regulations ultimately affect chip and system designs. During my postdoc, I continue this thrust in the context of post-Moore's datacenters.

Closer to traditional computer architecture, I am interested in energy and cost efficiency, datacenter architecture ([PolyRack](https://polyrack.epfl.ch/)), chiplets, software-hardware co-design ([DECADES Project](https://decades.cs.princeton.edu/)) and sys for ML ([SAIL@Princeton](https://sysml.cs.princeton.edu/index.html)).

***
<!-- authors, "title in quotes,", *conference in italics*, city, state, country, month year -->
### **Preprints**

<ul class='no_marker'>
	<li><b>SPAD: Specialized Prefill and Decode Hardware for Disaggregated LLM Inference</b></li>
	<li>Hengrui Zhang, Pratyush Patel, August Ning, and David Wentzlaff</li>
	<li>Oct 2025</li>
	<li><a href="https://arxiv.org/abs/2510.08544">[arxiv]</a> <a href="assets/papers/spad-arxiv-2025.pdf">[pdf]</a></li>
</ul>

<!-- authors, "title in quotes,", *conference in italics*, city, state, country, month year -->
### **Publications**

<ul class='no_marker'>
	<li><b>Orbital AI Datacenters: An Architectural Analysis</b></li>
	<li>Barry Lyu, August Ning, Ron Dreslinksi, and Nathan Bleier</li>
	<li><i>The 59th International Symposium on Micorarchitecture (MICRO 2026)</i></li>
</ul>

<ul class='no_marker'>
	<li><b>Chip Architectures Under Advanced Computing Sanctions</b></li>
	<li>August Ning and David Wentzlaff</li>
	<li><i>The 52nd International Symposium on Computer Architecture (ISCA 2025)</i></li>
	<li><a href="https://dl.acm.org/doi/10.1145/3695053.3731012">[ACM DL Open Access]</a> <a href="assets/papers/sanctions-isca-2025.pdf">[pdf]</a></li>
</ul>

<ul class='no_marker'>
	<li><b>Computer Architecture Under Economic Constraints</b></li>
	<li><i>PhD Thesis, Princeton University; May 2025</i></li>
</ul>


<ul class='no_marker'>
	<li><b>Revisiting Computation for Research: Practices and Trends</b></li>
	<li>Jeremiah Giordani*, Ziyang Xu*, <i>Et al.</i></li>
	<li><i>2024 International Conference for High Performance Computing, Networking, Storage and Analysis (SC24)</i></li>
	<li><a href="https://dl.acm.org/doi/abs/10.1109/SC41406.2024.00076">[ACM DL]</a> <a href="assets/papers/computing-trends-sc-2024.pdf">[pdf]</a></li>
</ul>

<ul class='no_marker'>
	<li><b>LLMCompass: Enabling Efficient Hardware Design for Large Language Model Inference</b></li>
	<li>Hengrui Zhang, August Ning, Rohan Prabhakar, and David Wentzlaff</li>
	<li><i>The 51th International Symposium on Computer Architecture (ISCA 2024)</i></li>
	<li><a href="https://ieeexplore.ieee.org/document/10609604">[IEEE Xplore]</a> <a href="assets/papers/llmcompass-isca-2024.pdf">[pdf]</a> <a href="https://github.com/PrincetonUniversity/llmCompass/">[Github repo]</a> <a href="https://www.youtube.com/watch?v=OlF5D0HDJTE">[Lightning talk]</a></li>
</ul>


<ul class='no_marker'>
	<li><b>CIFER: A Cache-Coherent 12nm 16mm<sup>2</sup> SoC With Four 64-Bit RISC-V Application Cores, 18 32-Bit RISC-V Compute Cores, and a 1541 LUT6/mm<sup>2</sup> Synthesizable eFPGA</b></li>
	<li>Ang Li, <i>Et al.</i></li>
	<li><i>IEEE Solid-State Circuits Letters</i>, Aug 2023</li>
	<li><a href="https://ieeexplore.ieee.org/document/10210635">[IEEE Xplore]</a> <a href="assets/papers/cifer-sscl-2023.pdf">[pdf]</a></li>
</ul>

<ul class='no_marker'>
	<li><b>Supply Chain Aware Computer Architecture</b></li>
	<li>August Ning, Georgios Tziantzioulis, and David Wentzlaff</li>
	<li><i>The 50th International Symposium on Computer Architecture (ISCA 2023)</i></li>
	<li><a href="https://dl.acm.org/doi/10.1145/3579371.3589052">[ACM DL Open Access]</a> <a href="assets/papers/supply-chain-isca-2023.pdf">[pdf]</a> <a href="https://github.com/PrincetonUniversity/ttm-cas/">[Github repo]</a></li>
</ul>

<ul class='no_marker'>
	<li><b>CIFER: A 12nm, 16mm<sup>2</sup>, 22-Core SoC with a 1541 LUT6/mm<sup>2</sup>, 1.92 MOPS/LUT, Fully Synthesizable, Cache-Coherent, Embedded FPGA</b></li>
	<li>Ting-Jung Chang*, Ang Li*, <i>Et al.</i></li>
	<li><i>2023 IEEE Custom Integrated Circuits Conference (CICC 2023)</i></li>
	<li><a href="https://ieeexplore.ieee.org/abstract/document/10121294">[IEEE Xplore]</a> <a href="assets/papers/cifer-cicc-2023.pdf">[pdf]</a></li>
</ul>

<ul class='no_marker'>
	<li><b>DECADES: A 67mm<sup>2</sup>, 1.46TOPS, 55 Giga Cache-Coherent 64-bit RISC-V Instructions per second, Heterogeneous Manycore SoC with 109 Tiles including Accelerators, Intelligent Storage, and eFPGA in 12nm FinFET</b></li>
	<li>Fei Gao, <i>Et al.</i></li>
	<li><i>2023 IEEE Custom Integrated Circuits Conference (CICC 2023)</i></li>
	<li><b>Best Student Paper Award Nominee!</b></li>
	<li><a href="https://ieeexplore.ieee.org/document/10121257">[IEEE Xplore]</a> <a href="assets/papers/decades-cicc-2023.pdf">[pdf]</a> <b>New! Nov 2024</b> <a href="https://github.com/PrincetonUniversity/stripes">[Stripes Open Source]</a></li>
</ul>

<ul class='no_marker'>
	<li><b>Duet: Creating Harmony between Processors and Embedded FPGAs</b></li>
	<li>Ang Li, August Ning, and David Wentzlaff</li>
	<li><i>2023 IEEE International Symposium on High-Performance Computer Architecture (HPCA 2023)</i></li>
	<li><a href="https://ieeexplore.ieee.org/document/10070989">[IEEE Xplore]</a> <a href="assets/papers/duet-hpca-2023.pdf">[pdf]</a> <a href="https://github.com/PrincetonUniversity/duet">[Github repo]</a></li>
</ul>

<ul class='no_marker'>
	<li><b>Variation-Aware Delay Fault Testing for Carbon-Nanotube FET Circuits</b></li>
	<li>Sanmitra Banerjee, Arjun Chaudhuri, August Ning and Krishnendu Chakrabarty</li>
	<li><i>IEEE Transactions on Very Large Scale Integration (VLSI) Systems</i>, Feb 2021</li>
	<li><a href="https://ieeexplore.ieee.org/document/9316977">[IEEE Xplore]</a> <a href="assets/papers/vadft-cntfet-tvlsi-2021.pdf">[pdf]</a></li>
</ul>

### **Workshops/Presentations**

<ul class='no_marker'>
	<li><b>Design Space Exploration for Optimal Silicon-Efficient Server Chiplets</b></li>
	<li>Ayan Chakraborty, <i>Et al.</i></li>
	<li><i>HotInfra 2026 at ISCA 2026</i>, Jun 2026</li>
	<li><a href="assets/papers/optimal-server-chiplets-hotinfra-2026.pdf">[pdf]</a></li>
</ul>


<ul class='no_marker'>
	<li><b>Power Breakdowns and PUE Implications of Air-Cooled and Direct-Liquid-Cooled Servers</b></li>
	<li>August Ning, Xavier Ouvrard, and Babak Falsafi</li>
	<li>2026 OCP EMEA Summit: <a href="assets/papers/server-power-measurement-ocp-emea-2026.pdf">[slides]</a></li>
	<li>SC4RC: <a href="assets/papers/server-power-measurement-sc4rc-2026.pdf">[poster]</a></li>
	<li>HotInfra 2026: <a href="assets/papers/server-power-measurement-hotinfra-2026.pdf">[pdf]</a></li>
</ul>

<ul class='no_marker'>
	<li><b>Computer Architectures for Chip Surplus</b></li>
	<li>August Ning and David Wentzlaff</li>
	<li><i>ACM Student Research Competition at MICRO 2022</i>, Oct 2022</li>
	<li><a href="assets/papers/chip-surplus-src-micro-2022.pdf">[poster]</a></li>
</ul>

<ul class='no_marker'>
	<li><b>Supply Chain Aware Chip Architecture</b></li>
	<li>August Ning, Georgios Tziantzioulis, and David Wentzlaff</li>
	<li><i>The Fourth Young Architect Workshop at ASPLOS 2022</i>, Mar 2022</li>
	<li><a href="assets/papers/supply-chain-yarch-asplos-2022.pdf">[poster]</a></li>
</ul>

---

I am passionate about building research and student communities. I served on the [Computer Architecture Student Association](https://sigarch.org/casa/) steering committee and I was the graduate liason for [Princeton ACM](https://princetonacm.github.io/). I was also a resident graduate student at [Whitman College](https://whitmancollege.princeton.edu/) (Go Whales!). If you're ever in the area or meet me at a conference, please reach out and say hello!

---

[Linkedin](https://linkedin.com/in/{{ site.linkedin }}) / [Twitter](https://twitter.com/{{ site.twitter }}) / [Github](https://github.com/{{ site.github }}) / [Google Scholar](https://scholar.google.com/citations?user={{ site.google_scholar }}) / [DBLP](https://dblp.org/pid/284/6904.html) 
/ [ORCID](https://orcid.org/0000-0002-3331-7958) / [CV]({{ site.cv_filepath }})

This website is built with [Jekyll](https://github.com/jekyll/jekyll) using a modified [no style, please!](https://github.com/riggraz/no-style-please) theme.
