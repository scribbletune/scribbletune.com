---
layout: default
title: Plugins & Tools
permalink: /plugins/
---

<div class="container pt-5">
<h2>Plugins &amp; Tools</h2>

<style>
  .download-btn {
    display: inline-block;
    background-color: #000;
    color: white !important;
    padding: 10px 18px;
    text-decoration: none !important;
    border-radius: 5px;
    font-family: system-ui, -apple-system, 'Segoe UI', sans-serif;
    font-weight: 700;
    border: 2px solid #000;
    margin: 4px 8px 4px 0;
    transition: background-color 0.2s ease;
  }

  .download-btn:hover {
    background-color: #222;
    transform: translateY(-1px);
  }

  .download-btns {
    margin: 12px 0 24px;
  }

  .tab-content > h4:first-child {
    font-family: system-ui, -apple-system, 'Segoe UI', sans-serif;
    font-weight: 700;
  }

  .inline-link {
    color: #c47038 !important;
    font-weight: bold;
  }

  .inline-link:hover {
    color: #a85e2a !important;
  }

  .video-wrapper {
    position: relative;
    width: 100%;
    height: 0;
    padding-bottom: 56.25%;
    margin: 20px 0;
  }

  .video-wrapper iframe {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
  }

  .plugins-layout {
    display: flex;
    gap: 0;
    align-items: flex-start;
  }

  .plugin-sidebar {
    flex: 0 0 200px;
    min-width: 160px;
    border-right: 2px solid #666;
    margin-right: 30px;
  }

  .plugin-nav {
    display: flex;
    flex-direction: column;
  }

  .tab-button {
    display: block;
    width: 100%;
    padding: 12px 16px;
    background: none;
    border: none;
    cursor: pointer;
    font-size: 15px;
    font-weight: 500;
    color: #666;
    text-align: left;
    transition: all 0.2s ease;
    border-left: 3px solid transparent;
  }

  .tab-button:hover {
    color: #333;
    background-color: #f5f5f5;
  }

  .tab-button.active {
    color: white;
    background-color: #333;
    border-left-color: #000;
  }

  .plugin-main {
    flex: 1;
    min-width: 0;
  }

  .tab-content {
    display: none;
  }

  .tab-content.active {
    display: block;
    animation: fadeIn 0.3s ease-in-out;
  }

  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
  }

  @media (max-width: 768px) {
    .plugins-layout {
      flex-direction: column;
    }

    .plugin-sidebar {
      flex: none;
      width: 100%;
      border-right: none;
      border-bottom: 2px solid #666;
      margin-right: 0;
      margin-bottom: 20px;
    }

    .plugin-nav {
      flex-direction: row;
      flex-wrap: wrap;
      gap: 4px;
    }

    .tab-button {
      flex: 1 1 auto;
      min-width: calc(50% - 4px);
      text-align: center;
      border-left: none;
      border-bottom: 3px solid transparent;
      font-size: 14px;
    }

    .tab-button.active {
      border-left-color: transparent;
      border-bottom-color: #000;
    }
  }

  @media (max-width: 480px) {
    .tab-button {
      min-width: 100%;
      font-size: 13px;
    }
  }
</style>

<div style="margin-bottom: 1.5rem; font-size: 1.25rem;">Explore plugins, extensions, and tools that extend Scribbletune's concepts and pattern language into different music production environments.</div>

<div class="plugins-layout">
  <div class="plugin-sidebar">
    <nav class="plugin-nav">
      <button class="tab-button active" onclick="showTab(event, 'tone-vst')">Tone VST3/AU/CLAP Plugin</button>
      <button class="tab-button" onclick="showTab(event, 'thud-vst')">Thud VST3/AU/CLAP Plugin</button>
      <button class="tab-button" onclick="showTab(event, 'growl-vst')">Growl VST3/AU/CLAP Plugin</button>
      <button class="tab-button" onclick="showTab(event, 'riff-vst')">Riff VST3/AU Plugin</button>
      <button class="tab-button" onclick="showTab(event, 'riff-live')">Riff Max for Live</button>
      <button class="tab-button" onclick="showTab(event, 'riff-bitwig')">Riff for Bitwig</button>
      <button class="tab-button" onclick="showTab(event, 'drummer-vst')">Drummer VST3/AU Plugin</button>
      <button class="tab-button" onclick="showTab(event, 'drummer-live')">Drummer Max for Live</button>
      <button class="tab-button" onclick="showTab(event, 'drummer-bitwig')">Drummer for Bitwig</button>
      <button class="tab-button" onclick="showTab(event, 'pnt')">Patch Notation Tool</button>
      <button class="tab-button" onclick="showTab(event, 'johann')">Johann</button>
    </nav>
  </div>
  <div class="plugin-main">

<div id="tone-vst" class="tab-content active">
  <h4>Tone VST3/AU/CLAP Plugin v0.5.0</h4>

  <p><strong>Tone</strong> is a stepped parametric EQ with built-in saturation, available as VST3 and CLAP on macOS and Windows, and Audio Unit on macOS.</p>

  <div class="download-btns">
    <a class="download-btn" href="https://drive.google.com/file/d/1hS2XjSPGzG7e98uQjZv_yvQgVW6Y_Yye/view?usp=sharing" onclick="gtag('event', 'download_click', {transport_type: 'beacon', file_name: 'Tone for Mac'})">Download Tone for Mac</a>
    <a class="download-btn" href="https://drive.google.com/file/d/1rzQzjoFnor3X_PZw88-gPyhgdfokjMHy/view?usp=sharing" onclick="gtag('event', 'download_click', {transport_type: 'beacon', file_name: 'Tone for Windows'})">Download Tone for Windows</a>
  </div>

  <img src="/images/tone.png" alt="Tone Stepped Parametric EQ">

  <h4>Features</h4>

  <ul>
    <li>Six bands plus high-pass and low-pass filters, with up to 18 dB of boost or cut per band</li>
    <li>Stepped frequencies and Qs, like a hardware EQ: quick to dial in, easy to recall</li>
    <li>31 third-octave frequency steps on every band, from 20 Hz to 20 kHz</li>
    <li>Band 1 switches to a low shelf and band 6 to a high shelf</li>
    <li>Saturation that follows your EQ: only the frequencies you boost get driven, and the rest stays clean</li>
    <li>Four saturation curves: Soft, Asym, Clip, Fold</li>
    <li>True response curve: the display shows what the filters are actually doing, not an approximation</li>
    <li>Live spectrum analyser showing your signal before and after the EQ</li>
    <li>Zero latency</li>
    <li>81 factory presets in 10 categories, from kicks and bass to vocals and mastering, plus save your own</li>
    <li>Resizable UI: drag the bottom-right corner to any size</li>
  </ul>
</div>

<div id="thud-vst" class="tab-content">
  <h4>Thud VST3/AU/CLAP Plugin v0.5.0</h4>

  <p><strong>Thud</strong> is a kick synthesizer available as VST3 and CLAP on macOS and Windows, and Audio Unit on macOS.</p>

  <div class="download-btns">
    <a class="download-btn" href="https://drive.google.com/file/d/1eNKYNiqKjoFMiKBS4kJcbAUAvD7GA7c3/view?usp=sharing" onclick="gtag('event', 'download_click', {transport_type: 'beacon', file_name: 'Thud for Mac'})">Download Thud for Mac</a>
    <a class="download-btn" href="https://drive.google.com/file/d/1iumw6iS_TvDSJCMHWpx6-iqoks7S-S4a/view?usp=sharing" onclick="gtag('event', 'download_click', {transport_type: 'beacon', file_name: 'Thud for Windows'})">Download Thud for Windows</a>
  </div>

  <img src="/images/thud.png" alt="Thud Kick Synthesizer">

  <h4>Features</h4>

  <ul>
    <li>Four drawable envelopes — pitch, amp, noise, drive — sharing one editor</li>
    <li>Log-domain pitch sweep, with note names on every node</li>
    <li>Zoomable time axis, down to a fraction of the hit</li>
    <li>Noise layer with independent high-pass and low-pass</li>
    <li>Drive stage with four curves — Soft, Asym, Clip, Fold — oversampled 8×</li>
    <li>12 factory presets, including hats, a snare and a tom</li>
    <li>Save your own presets, with undo and redo</li>
    <li>Resizable UI — drag the bottom-right corner to any size</li>
  </ul>
</div>

<div id="growl-vst" class="tab-content">
  <h4>Growl VST3/AU/CLAP Plugin v0.5.0</h4>

  <p><strong>Growl</strong> is a bass synthesizer available as VST3 and CLAP on macOS and Windows, and Audio Unit on macOS.</p>

  <div class="download-btns">
    <a class="download-btn" href="https://drive.google.com/file/d/1hCqYpFSY9Yk_SNqfswRDW0DDvncsat7W/view?usp=sharing" onclick="gtag('event', 'download_click', {transport_type: 'beacon', file_name: 'Growl for Mac'})">Download Growl for Mac</a>
    <a class="download-btn" href="https://drive.google.com/file/d/1swtJj8XhNXI51VWKSeJNkr_u7hG-HHN6/view?usp=sharing" onclick="gtag('event', 'download_click', {transport_type: 'beacon', file_name: 'Growl for Windows'})">Download Growl for Windows</a>
  </div>

  <img src="/images/growl.png" alt="Growl Bass Synthesizer">

  <h4>Features</h4>

  <ul>
    <li>Additive band-limited wavetable oscillator — every harmonic synthesised individually, so none of them can alias</li>
    <li>Per-harmonic trim on H1 and H2 — pull the fundamental out from under your kick without a sidechain or a high-pass</li>
    <li>Zero-delay-feedback ladder filter with saturation in the loop</li>
    <li>Two pluck envelopes on the cutoff, with a blend control</li>
    <li>Tempo sync on every envelope, from 1/64 to 1/2 — the filter sweep lands on the grid, not near it</li>
    <li>Second oscillator as sub, layer or FM modulator — FM works even at zero level</li>
    <li>Ratios snap to simple rationals, so the result stays pitched</li>
    <li>Band-split saturation — drive the top end hard while the low end stays clean</li>
    <li>Bake the crossover's phase into the wave instead of the signal — the bite without the group delay</li>
    <li>Four drive curves — Soft, Asym, Clip, Fold</li>
    <li>9 factory presets, plus save your own</li>
    <li>Resizable UI — drag the bottom-right corner to any size</li>
  </ul>
</div>

<div id="riff-vst" class="tab-content">
  <h4>Riff VST3/AU Plugin v0.9.1</h4>

  <p><strong>Riff</strong> is a VST3/AU plugin that brings Scribbletune's pattern-based music generation directly into your DAW. It's also available as an AU plugin and a standalone app for Mac OS and Windows.</p>

  <div class="download-btns">
    <a class="download-btn" href="https://drive.google.com/file/d/1yYgee7RQxX2OoEWKlFtnHjj8dIKYJ-Hd/view?usp=sharing" onclick="gtag('event', 'download_click', {transport_type: 'beacon', file_name: 'Riff for Mac'})">Download Riff for Mac</a>
    <a class="download-btn" href="https://drive.google.com/file/d/1Uv4p6N6tKG-v9C4xDK-q0oJlW3fTnpE7/view?usp=sharing" onclick="gtag('event', 'download_click', {transport_type: 'beacon', file_name: 'Riff for Windows'})">Download Riff for Windows</a>
  </div>

  <img src="/images/riff-v0.9.0.png" alt="Riff VST3 Plugin">

  <div class="video-wrapper">
    <iframe src="https://www.youtube.com/embed/IlwI-7ojcyI" title="Riff VST3/AU Plugin Demo" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
  </div>

  <h4>Features</h4>

  <ul>
    <li>Pattern-based melody and rhythm generation</li>
    <li>Real-time parameter control</li>
    <li>Integration with popular DAWs</li>
    <li>Built on Scribbletune's proven algorithms</li>
  </ul>

</div>

<div id="riff-live" class="tab-content">
  <h4>Riff Max for Live Device</h4>

  <p>Transform your music production workflow with Riff, a sophisticated Max for Live device that generates realistic drum sequences and melodic patterns. Built with TypeScript and optimized for professional music creation.</p>

  <div class="download-btns">
    <a class="download-btn" href="https://drive.google.com/file/d/1dSTIhe4Rmtj7csgCujMD18G9rYu7dhMX/view?usp=sharing" onclick="gtag('event', 'download_click', {transport_type: 'beacon', file_name: 'Riff Max for Live'})">Download Riff Max for Live</a>
  </div>

  <p>Works with Ableton Live 11 &amp; 12.</p>

  <img src="/images/riff4live11.png" alt="Riff Max for Live device">

  <div class="video-wrapper">
    <iframe src="https://www.youtube.com/embed/cA_SYO2TI3M" title="Riff Max for Live Device Demo" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
  </div>

  <ul>
    <li><strong>Melodic Riff Generation</strong> - Create melodic patterns with scale and chord progression support for complete musical arrangements</li>
    <li><strong>Real-Time Integration</strong> - Seamlessly generates MIDI clips directly in Ableton Live for immediate use in your productions OR live performance</li>
    <li><strong>Manual and preset pattern generation</strong> - Enter patterns manually or chose a preset for generation</li>
  </ul>
</div>

<div id="riff-bitwig" class="tab-content">
  <h4>Riff for Bitwig Controller Script v0.9.1</h4>

  <p><strong>Riff for Bitwig</strong> is a controller script that brings Scribbletune's pattern-based music generation directly into Bitwig Studio. This JavaScript-based controller script is a port of the popular Riff VST3 plugin, optimized for Bitwig's unique workflow. It is free to use and <a class="inline-link" href="https://github.com/scribbletune/scribble-for-bitwig">open sourced via GitHub</a>.</p>

  <div class="download-btns">
    <a class="download-btn" href="https://drive.google.com/file/d/1eB_OQ08D6CYxrU6Wgzfn44sjWns7cIoz/view?usp=sharing" onclick="gtag('event', 'download_click', {transport_type: 'beacon', file_name: 'Riff for Bitwig'})">Download Riff for Bitwig</a>
  </div>

  <img src="/images/riff4bitwig.png" alt="Riff for Bitwig">

  <h4>Features</h4>

  <ul>
<li>Two modes: Riffs (monophonic) and Chords (polyphonic progressions)</li>
<li>16 pattern styles: pulse, melody, syncopated, breakbeat, buildup, conversation, stutter, hypnotic, and more</li>
<li>Pattern combinations: A, AAAB, ABAC, ABBB, ABCD, AAABAAAC, ABACABAD</li>
<li>12 musical scales: Ionian, Dorian, Phrygian, Lydian, Mixolydian, Aeolian, Locrian, Harmonic Minor, Pentatonic Major/Minor, Blues, Chromatic</li>
<li>Scale filtering: all, odd, even, first half, second half, thirds</li>
<li>7 chord progressions: I-V-vi-IV, I-IV-V, vi-IV-I-V, I-vi-IV-V, ii-V-I, I-V, I-IV</li>
<li>Variable note lengths from 16n to 4m</li>
<li>Pattern reuse option for variations</li>
  </ul>

  <div class="video-wrapper">
    <iframe src="https://www.youtube.com/embed/Pxa6T1t0Ips" title="Riff for Bitwig Demo" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
  </div>

  <h4>How to install and use Riff for Bitwig</h4>

  <ul>
    <li>Download the controller script Riff.control.js by clicking the above button (it will take you to Google drive for the download)</li>
    <li>Copy the JS to Bitwig Studio's Controllers Scripts folder (on Mac this is in ~/Documents/Bitwig Studio/Controller Scripts</li>
    <li>Open Bitwig Studio and access the Controllers section in the Settings</li>
    <li>Click Add Controller and in the Hardware Vendors list, select Scribbletune and then Riff</li>
    <li>You should now see a controllers icon on the top right in the Bitwig window (it looks like a small keyboard).</li>
    <li>Make sure to create and select a MIDI clip and then expand Riff. Make changes to the settings the way you want and hit Generate!</li>
    <li>Selecting a MIDI clip is crucial. Once it s selected, you can keep hitting Generate till you like what you hear (you can also make changes directly to the generated MIDI)</li>
  </ul>

  <p>The following video walks through the download and installation steps on Mac OS. Similar steps apply on Windows.</p>

  <div class="video-wrapper">
    <iframe src="https://www.youtube.com/embed/-n78xOSXGWQ" title="Riff for Bitwig - Download and Install" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
  </div>
</div>

<div id="drummer-vst" class="tab-content">
  <h4>Drummer VST3/AU Plugin</h4>

  <p><strong>Drummer</strong> is a VST3/AU plugin that generates drum patterns using Scribbletune's pattern language and concepts. It's also available as an AU plugin and a standalone app for Mac OS and Windows.</p>

  <div class="download-btns">
    <a class="download-btn" href="https://drive.google.com/file/d/1vY3QALHcaKCD-RT8j9lt-IIOe-YVakSl/view?usp=sharing" onclick="gtag('event', 'download_click', {transport_type: 'beacon', file_name: 'Drummer for Mac'})">Download Drummer for Mac</a>
    <a class="download-btn" href="https://drive.google.com/file/d/1G0rG3xPHkDTU9Qh4-Py8F26U5pFSFgTe/view?usp=sharing" onclick="gtag('event', 'download_click', {transport_type: 'beacon', file_name: 'Drummer for Windows'})">Download Drummer for Windows</a>
  </div>

  <p><strong>Windows download issue:</strong> If Windows Defender blocks the download due to the standalone exe, you can download <a class="inline-link" href="https://drive.google.com/file/d/1nDIMd1lkdk6Fa2m-T5Icrmul6Br5X7_b/view?usp=sharing" onclick="gtag('event', 'download_click', {transport_type: 'beacon', file_name: 'Drummer VST3 for Windows'})">VST3</a> or <a class="inline-link" href="https://drive.google.com/file/d/1huIBme_8a6th9Cv0GC1QoZUgI3XXotHQ/view?usp=sharing" onclick="gtag('event', 'download_click', {transport_type: 'beacon', file_name: 'Drummer Clap for Bitwig'})">Clap (for Bitwig)</a> separately.</p>

  <img src="/images/drummer-vst.png" alt="Drummer VST3/AU Plugin">

  <div class="video-wrapper">
    <iframe src="https://www.youtube.com/embed/nB3zI5J2Yls" title="Drummer VST3/AU Plugin Demo" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
  </div>
  
  <h4>Key features:</h4>
  
  <ul>
    <li>260+ authentic patterns across 18+ genres (rock, funk, reggae, jazz, hip-hop, etc.)</li>
    <li>Intelligent variation engine that adds fills, flams, and human feel</li>
    <li>Genre-specific selection or full random mode</li>
    <li>Pattern complexity knob (minimal grooves → complex fills)</li>
    <li>Perfect integration with popular DAWs and drum devices</li>
    <li>Performance features like "remove kick" for live use</li>
    <li>Real-time parameter control</li>
    <li>Built on Scribbletune's proven algorithms</li>
  </ul>
</div>

<div id="drummer-live" class="tab-content">
  <h4>Drummer Max for Live Device</h4>

  <p>A Max for Live device that generates drum patterns using Scribbletune's pattern language and concepts. Instead of algorithmic generation or generic loops, Drummer is built around the "260 Drum Machine Patterns" book, extending it in interesting ways.</p>

  <div class="download-btns">
    <a class="download-btn" href="https://maxforlive.com/library/device.php?id=13431" onclick="gtag('event', 'download_click', {transport_type: 'beacon', file_name: 'Drummer Max for Live'})">Download Drummer Max for Live</a>
  </div>

  <p>Works with Ableton Live 11 &amp; 12.</p>

  <img src="/images/drummer.png" alt="Drummer - Max for Live device">

  <div class="video-wrapper">
    <iframe src="https://www.youtube.com/embed/H76q-O8APdI" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
  </div>
  
  <h4>Key features:</h4>
  
  <ul>
    <li>260+ authentic patterns across 18+ genres (rock, funk, reggae, jazz, hip-hop, etc.)</li>
    <li>Intelligent variation engine that adds fills, flams, and human feel</li>
    <li>Genre-specific selection or full random mode</li>
    <li>Pattern complexity knob (minimal grooves → complex fills)</li>
    <li>Perfect integration with Live's drum devices and NI Battery</li>
    <li>Performance features like "remove kick" for live use</li>
  </ul>
</div>

<div id="drummer-bitwig" class="tab-content">
  <h4>Drummer for Bitwig Controller Script v0.1.0</h4>

  <p><strong>Drummer for Bitwig</strong> is a controller script that brings Scribbletune's drum pattern generation directly into Bitwig Studio. This JavaScript-based controller script is a port of the popular Drummer VST3 plugin, optimized for Bitwig's unique workflow. It is free to use and <a class="inline-link" href="https://github.com/scribbletune/scribble-for-bitwig">open sourced via GitHub</a>.</p>

  <div class="download-btns">
    <a class="download-btn" href="https://drive.google.com/file/d/16BXvpZ2efxytctowCZinHRb2cKaIT79N/view" onclick="gtag('event', 'download_click', {transport_type: 'beacon', file_name: 'Drummer for Bitwig'})">Download Drummer for Bitwig</a>
  </div>

  <img src="/images/drummer-for-bitwig.png" alt="Drummer for Bitwig">

  <div class="video-wrapper">
    <iframe src="https://www.youtube.com/embed/RVCqJ2hTiC4" title="Drummer for Bitwig Demo" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
  </div>

  <h4>Key features:</h4>

  <ul>
    <li>260+ authentic patterns across 18+ genres (rock, funk, reggae, jazz, hip-hop, etc.)</li>
    <li>Intelligent variation engine that adds fills, flams, and human feel</li>
    <li>Genre-specific selection or full random mode</li>
    <li>Pattern complexity setting (minimal grooves → complex fills)</li>
    <li>Use with Bitwig's native drum sampler instrument or Native Instruments Battery</li>
    <li>Performance features like "remove kick" for live use</li>
  </ul>
</div>

<div id="pnt" class="tab-content">
  <h4>Patch Notation Tool</h4>

  <p><strong>Patch Notation Tool</strong> is a browser-based webapp for building Eurorack and VCV Rack patch diagrams using the official <a class="inline-link" href="https://www.patchandtweak.com/patch-symbols-explained/">PATCH &amp; TWEAK</a> patch symbols.</p>

  <div class="download-btns">
    <a class="download-btn" href="https://scribbletune.github.io/patch-notation-tool/" onclick="gtag('event', 'download_click', {transport_type: 'beacon', file_name: 'Patch Notation Tool'})">Open Patch Notation Tool</a>
  </div>

  <img src="/images/pnt.png" alt="Patch Notation Tool">

  <div class="video-wrapper">
    <iframe src="https://www.youtube.com/embed/L2ui9IocaAo" title="Patch Notation Tool Demo" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
  </div>

  <h4>Features</h4>
  <ul>
    <li>91 SVG symbol assets from the PATCH &amp; TWEAK symbol library</li>
    <li>Drag-and-drop patch canvas with pan, zoom, reset view, fit-to-content, and grid snapping</li>
    <li>Tool modes for selection, cable patching, and inline text annotations</li>
    <li>Cable types with distinct colors: sound, modulation, gate/trigger, clock, and pitch</li>
    <li>Local patch library backed by IndexedDB, plus JSON import/export</li>
    <li>SVG and PNG export</li>
  </ul>
  </div>

<div id="johann" class="tab-content">
  <h4>Johann</h4>

  <p><strong>Johann</strong> is a browser-based tool built with Scribbletune that visualises any scale or chord across an entire guitar fretboard or piano keyboard — so you can see exactly where every note sits and use it as a reference chart while you practice.</p>

  <div class="download-btns">
    <a class="download-btn" href="https://johann.scribbletune.com/" onclick="gtag('event', 'download_click', {transport_type: 'beacon', file_name: 'Johann'})">Open Johann</a>
  </div>

  <img src="/images/johann.png" alt="Johann" style="border-radius: 8px; box-shadow: 0 2px 16px rgba(0,0,0,0.12);">

  <h4>Features</h4>
  <ul>
    <li>Visualise any scale or chord across a full guitar fretboard or piano keyboard</li>
    <li>Instantly generates a reference chart for any key and scale you are practicing</li>
    <li>Built with Scribbletune's music theory engine</li>
  </ul>
</div>
  </div>
</div>

<script>
function showTab(evt, tabName) {
  var i, tabcontent, tablinks;
  
  // Hide all tab contents
  tabcontent = document.getElementsByClassName("tab-content");
  for (i = 0; i < tabcontent.length; i++) {
    tabcontent[i].classList.remove("active");
  }
  
  // Remove active class from all tab buttons
  tablinks = document.getElementsByClassName("tab-button");
  for (i = 0; i < tablinks.length; i++) {
    tablinks[i].classList.remove("active");
  }
  
  // Show the selected tab and mark button as active
  document.getElementById(tabName).classList.add("active");
  if (evt && evt.currentTarget) {
    evt.currentTarget.classList.add("active");
  } else {
    // Find and activate the correct button when called programmatically
    var buttons = document.querySelectorAll('.tab-button');
    buttons.forEach(function(button) {
      if (button.getAttribute('onclick').includes(tabName)) {
        button.classList.add('active');
      }
    });
  }
  
  // Update URL hash without triggering browser scroll-to-anchor
  history.replaceState(null, '', '#' + tabName);
}

function loadTabFromHash() {
  var hash = window.location.hash.substring(1);
  var validTabs = ['tone-vst', 'thud-vst', 'growl-vst', 'riff-vst', 'riff-live', 'riff-bitwig', 'drummer-vst', 'drummer-live', 'drummer-bitwig', 'pnt', 'johann'];

  if (hash && validTabs.includes(hash)) {
    showTab(null, hash);
  }
}

// Load tab based on hash when page loads
document.addEventListener('DOMContentLoaded', function() {
  loadTabFromHash();
});

// Handle browser back/forward navigation
window.addEventListener('hashchange', function() {
  loadTabFromHash();
});

</script>
</div>
