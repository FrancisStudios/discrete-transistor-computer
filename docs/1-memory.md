# Memory

So I wanted to design a **memory cell**, but I didn't just wanted to use something I learned as a "shape" - of course I knew about flip-flops but I wanted to design mine from ground-up. So instead I used what I knew about transistors.

So I set one of them up in a simple configuration just like this:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 380" width="420" height="380">
  <style>
    .wire { stroke: #ffffff; stroke-width: 2.5; fill: none; stroke-linecap: round; stroke-linejoin: round; }
    .comp { stroke: #ffffff; stroke-width: 2.5; fill: none; stroke-linecap: round; stroke-linejoin: round; }
    .fill-dark { fill: #ffffff; }
    .label { font-family: system-ui, -apple-system, sans-serif; font-size: 14px; font-weight: 600; fill: #ffffff; }
    .sublabel { font-family: system-ui, -apple-system, sans-serif; font-size: 12px; fill: #ffffff; }
  </style>

  
  <line x1="60" y1="40" x2="340" y2="40" class="wire" />
  <text x="45" y="45" class="label" text-anchor="end">VCC</text>

  
  
  <line x1="250" y1="40" x2="250" y2="70" class="wire" />
  <circle cx="250" cy="40" r="3.5" class="fill-dark" />

  
  <polyline points="250,70 240,76 260,86 240,96 260,106 240,116 260,126 250,132" class="comp" />
  <text x="272" y="106" class="label">R</text>

  
  <line x1="250" y1="132" x2="250" y2="160" class="wire" />

  
  <polygon points="236,160 264,160 250,185" class="comp fill-dark" />
  <line x1="234" y1="185" x2="266" y2="185" class="comp" />
  <text x="272" y="177" class="label">D</text>

  
  <line x1="250" y1="185" x2="250" y2="235" class="wire" />

  
  
  <circle cx="236" cy="255" r="28" class="comp" stroke-width="2" />
  
  <line x1="224" y1="235" x2="224" y2="275" class="comp" stroke-width="3.5" />
  
  <line x1="224" y1="247" x2="250" y2="235" class="wire" />
  
  <line x1="224" y1="263" x2="250" y2="275" class="wire" />
  
  <polygon points="250,275 239,274 244,266" class="fill-dark" />
  <text x="274" y="260" class="label">Q (NPN)</text>

  
  
  <line x1="90" y1="40" x2="90" y2="255" class="wire" />
  <circle cx="90" cy="40" r="3.5" class="fill-dark" />
  <line x1="90" y1="255" x2="100" y2="255" class="wire" />

  
  <circle cx="100" cy="255" r="3" class="comp" fill="#fff" />
  <circle cx="136" cy="255" r="3" class="comp" fill="#fff" />
  <line x1="98" y1="244" x2="138" y2="244" class="comp" />
  <line x1="118" y1="244" x2="118" y2="233" class="comp" />
  <line x1="110" y1="233" x2="126" y2="233" class="comp" />
  <text x="118" y="225" class="sublabel" text-anchor="middle">SW</text>

  
  <line x1="136" y1="255" x2="152" y2="255" class="wire" />

  
  <polyline points="152,255 157,247 165,263 173,247 181,263 189,247 197,263 202,255" class="comp" />
  <text x="177" y="238" class="sublabel" text-anchor="middle">R_B</text>

  
  <line x1="202" y1="255" x2="224" y2="255" class="wire" />

  
  <line x1="250" y1="275" x2="250" y2="325" class="wire" />
  
  <line x1="234" y1="325" x2="266" y2="325" class="comp" />
  <line x1="240" y1="333" x2="260" y2="333" class="comp" />
  <line x1="246" y1="341" x2="254" y2="341" class="comp" />
  <text x="250" y="360" class="label" text-anchor="middle">GND</text>
</svg>