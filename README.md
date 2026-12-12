# Jorge Luis Mayorga Taborda

I'm a **senior software engineer at LevelBlue** in Bogotá, Colombia. I build reporting tools for security teams. I studied electronics at Universidad de los Andes, where I worked on distributed control for traffic lights. These days I study power grids and how mobile robots coordinate.

[JLMT Lab](https://jlmayorgaco-me.vercel.app/) · [Engineering CV](https://jlmayorgaco-me.vercel.app/cv/) · [Research CV](https://jlmayorgaco-me.vercel.app/cv/research/) · [Email](mailto:mayorgajl@proton.me)

## How fast can you detect a drop in grid frequency?

I built [OpenFreqBench](https://github.com/jlmayorgaco/paper-P03-sgsma-frequency-estimators-benchmark) in Python to compare estimators on identical signals. In this simulation, the frequency drops from 60 to 58.91 Hz. I measured when each estimate first fell below 59.46 Hz.

<a href="https://jlmayorgaco-me.vercel.app/tutorials/reproduce-openfreqbench/">
  <picture>
    <source media="(max-width: 960px)" srcset="assets/frequency-step-compact.svg">
    <img width="100%" src="assets/frequency-step.svg" alt="Simulated frequency step at 527 ms. The zero-crossing detector first reads below 59.46 Hz at 537 ms and the interpolated DFT at 544 ms, seven milliseconds later.">
  </picture>
</a>

The zero-crossing detector crossed the threshold **7 ms earlier** than the interpolated DFT in this trial. If you looked only at the average error across all three trials, the methods would look almost identical.

[Reproduce the experiment](https://jlmayorgaco-me.vercel.app/tutorials/reproduce-openfreqbench/) · [Inspect the samples](https://github.com/jlmayorgaco/jlmayorgaco-me/blob/7801a7c3c1d3bc96ba13dae7ece4295c0b4a7607/src/data/openfreqbench-step.csv) · [SGSMA 2026 paper](https://doi.org/10.1109/SGSMA65955.2026.11618772)

<details>
<summary>How I measured the difference</summary>

I sampled the first trial every millisecond. The first reading below 59.46 Hz, near the midpoint of the step, came 10 ms after the drop for the zero-crossing detector (ZCD) and 17 ms after it for the interpolated discrete Fourier transform (IpDFT).

The mean of the three per-trial root-mean-square errors was 0.1083 Hz for ZCD and 0.1079 Hz for IpDFT. Our [published study](https://jlmayorgaco-me.vercel.app/papers/sgsma-2026-benchmarking/) covered 16 estimators across 34 scenarios.

</details>

## Software in production

At Asset Monitoring Solutions, I built telemetry dashboards and Node.js services for an industrial IoT platform supporting **over 10,000 connected devices**. I redesigned how one high-traffic API fetched data, cutting typical retrieval time from about 10 seconds to 3.

I later worked on Angular reporting tools at Alert Logic and Fortra. At LevelBlue, I use React and Next.js to build views that help security teams review the assets they monitor.

## Research and code

**Did the grid change, or did the sensor fail?** I'm testing how well a few phasor measurement units (PMUs) can distinguish those cases on the [IEEE 39-bus system](https://github.com/jlmayorgaco/paper-P07-physics-informed-sparse-pmu-event-inference).

| Project | What you can explore |
| --- | --- |
| [Traffic signals](https://github.com/jlmayorgaco/paper-P01-traffic-replicator) | A Python simulation of two intersections adjusting green time to local queues. My [undergraduate thesis](https://jlmayorgaco-me.vercel.app/papers/distributed-population-dynamics-traffic/) studied networks of three and nine intersections. |
| [Drone fleets](https://github.com/jlmayorgaco/multiagent-course-project-sim/blob/a5903b8fcfe48158b8c2cf03782377c72f7f6a4f/v2/comparing_n_drones_simulation.ipynb) | A simulation comparing one drone with ten as they search a plantation for infected palms. |
| [FPGA control](https://github.com/jlmayorgaco/fpga-kalman-filter/tree/main/src/p1_2nd_system_step_response) | A VHDL testbench from my ongoing Kalman filter project. My earlier [IECON 2015 paper](https://doi.org/10.1109/IECON.2015.7392735) covers real-time control emulation. |
| [RBiblioSynth](https://github.com/jlmayorgaco/r-biblio-synth) | My R package for merging and deduplicating literature searches, with a [worked example on frequency estimation](https://github.com/jlmayorgaco/r-biblio-synth/tree/main/examples/SCOPUS_POWER_SYSTEMS_FREQUENCY_ESTIMATOR). |
