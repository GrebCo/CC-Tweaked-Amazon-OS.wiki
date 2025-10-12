<html>
<body>
<!--StartFragment--><h1 data-start="195" data-end="238">UI.lua — CC:Tweaked Terminal UI Framework</h1>
<p data-start="240" data-end="500"><strong data-start="240" data-end="250">UI.lua</strong> is a lightweight, extensible terminal-based user interface library built for <a data-start="328" data-end="361" class="decorated-link cursor-pointer" rel="noopener" target="_new">CC:Tweaked<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a>.<br data-start="362" data-end="365">
It allows you to easily create dynamic graphical interfaces with buttons, labels, text fields, checkboxes, and renderers like MiniMark.</p>
<hr data-start="502" data-end="505">
<h2 data-start="507" data-end="518">Features</h2>
<ul data-start="520" data-end="962">
<li data-start="520" data-end="613">
<p data-start="522" data-end="613">Simple element creation — buttons, labels, checkboxes, text fields, and custom renderers.</p>
</li>
<li data-start="614" data-end="686">
<p data-start="616" data-end="686">Flexible positioning — absolute, relative, or percent-based layouts.</p>
</li>
<li data-start="687" data-end="746">
<p data-start="689" data-end="746">Automatic rendering loop — re-renders only when needed.</p>
</li>
<li data-start="747" data-end="821">
<p data-start="749" data-end="821">Scene system — organize your UI into menus, settings, and app screens.</p>
</li>
<li data-start="822" data-end="887">
<p data-start="824" data-end="887">Popup layering — stack scenes for modal dialogs and overlays.</p>
</li>
<li data-start="888" data-end="962">
<p data-start="890" data-end="962">Event handling — supports clicks, keypresses, scrolling, and text input.</p>
</li>
</ul>
<hr data-start="964" data-end="967">
<h2 data-start="969" data-end="977">Setup</h2>
<p data-start="979" data-end="1043">Place your <code data-start="990" data-end="998">UI.lua</code> file in your project folder, then import it:</p>
<pre class="overflow-visible!" data-start="1045" data-end="1090"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span><span class="hljs-keyword">local</span></span><span> ui = </span><span><span class="hljs-built_in">dofile</span></span><span>(</span><span><span class="hljs-string">"OSUtil/ui.lua"</span></span><span>)
</span></span></code></div></div></pre>
<p data-start="1092" data-end="1142">You’ll need a <strong data-start="1106" data-end="1123">context table</strong> to store UI state:</p>
<pre class="overflow-visible!" data-start="1144" data-end="1257"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span><span class="hljs-keyword">local</span></span><span> context = {
  elements = {},
  scenes = {},
  scripts = {},
  functions = {}
}

ui.init(context)
</span></span></code></div></div></pre>
<hr data-start="1259" data-end="1262">
<h2 data-start="1264" data-end="1283">Scene Management</h2>
<p data-start="1285" data-end="1391">Each <strong data-start="1290" data-end="1299">scene</strong> is a separate page or screen in your program — for example, a main menu or settings screen.</p>
<h3 data-start="1393" data-end="1415">Create a New Scene</h3>
<pre class="overflow-visible!" data-start="1417" data-end="1720"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span>ui.newScene(</span><span><span class="hljs-string">"MainMenu"</span></span><span>)

ui.label({
  text = </span><span><span class="hljs-string">"Welcome!"</span></span><span>,
  position = </span><span><span class="hljs-string">"center"</span></span><span>,
  fg = colors.yellow
})

ui.button({
  text = </span><span><span class="hljs-string">"Go to Settings"</span></span><span>,
  position = </span><span><span class="hljs-string">"center"</span></span><span>,
  yOffset = </span><span><span class="hljs-number">2</span></span><span>,
  bg = colors.green,
  colorPressed = colors.lime,
  onclick = </span><span><span class="hljs-function"><span class="hljs-keyword">function</span></span></span><span><span class="hljs-params">()</span></span><span>
    ui.setScene(</span><span><span class="hljs-string">"Settings"</span></span><span>)
  </span><span><span class="hljs-keyword">end</span></span><span>
})
</span></span></code></div></div></pre>
<h3 data-start="1722" data-end="1739">Switch Scenes</h3>
<pre class="overflow-visible!" data-start="1741" data-end="1775"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span>ui.setScene(</span><span><span class="hljs-string">"MainMenu"</span></span><span>)
</span></span></code></div></div></pre>
<p data-start="1777" data-end="1844">If a scene doesn’t exist, <code data-start="1803" data-end="1818">UI.setScene()</code> automatically creates it.</p>
<hr data-start="1846" data-end="1849">
<h2 data-start="1851" data-end="1876">Popup / Overlay Scenes</h2>
<p data-start="1878" data-end="1957">Scenes can be stacked to create popups or modal overlays using the scene stack:</p>
<pre class="overflow-visible!" data-start="1959" data-end="2637"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span>ui.pushScene(</span><span><span class="hljs-string">"ConfirmDownload"</span></span><span>)

ui.rectangle({
  width = </span><span><span class="hljs-number">30</span></span><span>,
  height = </span><span><span class="hljs-number">7</span></span><span>,
  position = </span><span><span class="hljs-string">"center"</span></span><span>,
  bg = colors.gray,
  filled = </span><span><span class="hljs-literal">true</span></span><span>
})

ui.label({
  text = </span><span><span class="hljs-string">"Are you sure you want to download?"</span></span><span>,
  position = </span><span><span class="hljs-string">"center"</span></span><span>,
  fg = colors.black,
  yOffset = </span><span><span class="hljs-number">-1</span></span><span>
})

ui.button({
  text = </span><span><span class="hljs-string">"Cancel"</span></span><span>,
  position = </span><span><span class="hljs-string">"center"</span></span><span>,
  xOffset = </span><span><span class="hljs-number">-6</span></span><span>,
  yOffset = </span><span><span class="hljs-number">2</span></span><span>,
  bg = colors.red,
  colorPressed = colors.orange,
  onclick = </span><span><span class="hljs-function"><span class="hljs-keyword">function</span></span></span><span><span class="hljs-params">()</span></span><span>
    ui.popScene()
  </span><span><span class="hljs-keyword">end</span></span><span>
})

ui.button({
  text = </span><span><span class="hljs-string">"Download"</span></span><span>,
  position = </span><span><span class="hljs-string">"center"</span></span><span>,
  xOffset = </span><span><span class="hljs-number">6</span></span><span>,
  yOffset = </span><span><span class="hljs-number">2</span></span><span>,
  bg = colors.green,
  colorPressed = colors.lime,
  onclick = </span><span><span class="hljs-function"><span class="hljs-keyword">function</span></span></span><span><span class="hljs-params">()</span></span><span>
    ui.popScene()
    </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"Starting download..."</span></span><span>)
  </span><span><span class="hljs-keyword">end</span></span><span>
})
</span></span></code></div></div></pre>
<p data-start="2639" data-end="2716">Popups are drawn above other scenes and receive click priority automatically.</p>
<hr data-start="2718" data-end="2721">
<h2 data-start="2723" data-end="2739">Element Types</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Type | Description
-- | --
label | Displays static text
button | Clickable button with optional toggle state
checkbox | Boolean toggle showing [x] or [ ]
textfield | Text input area with blinking cursor
rectangle | Draws a filled or bordered box
minimarkrenderer | Renders MiniMark markup (optional integration)

</div></div>
<hr data-start="4065" data-end="4068">
<h2 data-start="4070" data-end="4087">Running the UI</h2>
<p data-start="4089" data-end="4118">Use this main loop structure:</p>
<pre class="overflow-visible!" data-start="4120" data-end="4376"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span><span class="hljs-function"><span class="hljs-keyword">function</span></span></span><span> </span><span><span class="hljs-title">run</span></span><span><span class="hljs-params">()</span></span><span>
  </span><span><span class="hljs-function"><span class="hljs-keyword">function</span></span></span><span> </span><span><span class="hljs-title">updateEvents</span></span><span><span class="hljs-params">()</span></span><span>
    </span><span><span class="hljs-keyword">while</span></span><span> </span><span><span class="hljs-literal">true</span></span><span> </span><span><span class="hljs-keyword">do</span></span><span>
      ui.handleEvent()
    </span><span><span class="hljs-keyword">end</span></span><span>
  </span><span><span class="hljs-keyword">end</span></span><span>

  </span><span><span class="hljs-function"><span class="hljs-keyword">function</span></span></span><span> </span><span><span class="hljs-title">renderUI</span></span><span><span class="hljs-params">()</span></span><span>
    </span><span><span class="hljs-keyword">while</span></span><span> </span><span><span class="hljs-literal">true</span></span><span> </span><span><span class="hljs-keyword">do</span></span><span>
      ui.render()
      sleep(</span><span><span class="hljs-number">0.001</span></span><span>)
    </span><span><span class="hljs-keyword">end</span></span><span>
  </span><span><span class="hljs-keyword">end</span></span><span>

  parallel.waitForAny(renderUI, updateEvents)
</span><span><span class="hljs-keyword">end</span></span><span>

run()
</span></span></code></div></div></pre>
<hr data-start="4378" data-end="4381">
<h2 data-start="4383" data-end="4397">Example App</h2>
<p data-start="4399" data-end="4453">Here’s a minimal working example you can copy and run:</p>
<pre class="overflow-visible!" data-start="4455" data-end="5607"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span><span class="hljs-keyword">local</span></span><span> ui = </span><span><span class="hljs-built_in">dofile</span></span><span>(</span><span><span class="hljs-string">"OSUtil/ui.lua"</span></span><span>)

</span><span><span class="hljs-keyword">local</span></span><span> context = {
  elements = {},
  scenes = {},
  scripts = {},
  functions = {}
}

ui.init(context)

</span><span><span class="hljs-comment">-- Scene: Main Menu</span></span><span>
ui.newScene(</span><span><span class="hljs-string">"MainMenu"</span></span><span>)

ui.label({
  text = </span><span><span class="hljs-string">"Hello World!"</span></span><span>,
  position = </span><span><span class="hljs-string">"center"</span></span><span>,
  fg = colors.yellow
})

ui.button({
  text = </span><span><span class="hljs-string">"Open Popup"</span></span><span>,
  position = </span><span><span class="hljs-string">"center"</span></span><span>,
  yOffset = </span><span><span class="hljs-number">2</span></span><span>,
  bg = colors.blue,
  colorPressed = colors.lightBlue,
  onclick = </span><span><span class="hljs-function"><span class="hljs-keyword">function</span></span></span><span><span class="hljs-params">()</span></span><span>
    ui.pushScene(</span><span><span class="hljs-string">"Popup"</span></span><span>)
  </span><span><span class="hljs-keyword">end</span></span><span>
})

</span><span><span class="hljs-comment">-- Scene: Popup</span></span><span>
ui.newScene(</span><span><span class="hljs-string">"Popup"</span></span><span>)

ui.rectangle({
  width = </span><span><span class="hljs-number">20</span></span><span>,
  height = </span><span><span class="hljs-number">5</span></span><span>,
  position = </span><span><span class="hljs-string">"center"</span></span><span>,
  bg = colors.gray,
  filled = </span><span><span class="hljs-literal">true</span></span><span>
})

ui.label({
  text = </span><span><span class="hljs-string">"This is a popup!"</span></span><span>,
  position = </span><span><span class="hljs-string">"center"</span></span><span>,
  fg = colors.black,
  yOffset = </span><span><span class="hljs-number">-1</span></span><span>
})

ui.button({
  text = </span><span><span class="hljs-string">"Close"</span></span><span>,
  position = </span><span><span class="hljs-string">"center"</span></span><span>,
  yOffset = </span><span><span class="hljs-number">1</span></span><span>,
  bg = colors.red,
  colorPressed = colors.orange,
  onclick = </span><span><span class="hljs-function"><span class="hljs-keyword">function</span></span></span><span><span class="hljs-params">()</span></span><span>
    ui.popScene()
  </span><span><span class="hljs-keyword">end</span></span><span>
})

ui.setScene(</span><span><span class="hljs-string">"MainMenu"</span></span><span>)

</span><span><span class="hljs-function"><span class="hljs-keyword">function</span></span></span><span> </span><span><span class="hljs-title">run</span></span><span><span class="hljs-params">()</span></span><span>
  </span><span><span class="hljs-function"><span class="hljs-keyword">function</span></span></span><span> </span><span><span class="hljs-title">updateEvents</span></span><span><span class="hljs-params">()</span></span><span>
    </span><span><span class="hljs-keyword">while</span></span><span> </span><span><span class="hljs-literal">true</span></span><span> </span><span><span class="hljs-keyword">do</span></span><span>
      ui.handleEvent()
    </span><span><span class="hljs-keyword">end</span></span><span>
  </span><span><span class="hljs-keyword">end</span></span><span>
  </span><span><span class="hljs-function"><span class="hljs-keyword">function</span></span></span><span> </span><span><span class="hljs-title">renderUI</span></span><span><span class="hljs-params">()</span></span><span>
    </span><span><span class="hljs-keyword">while</span></span><span> </span><span><span class="hljs-literal">true</span></span><span> </span><span><span class="hljs-keyword">do</span></span><span>
      ui.render()
      sleep(</span><span><span class="hljs-number">0.001</span></span><span>)
    </span><span><span class="hljs-keyword">end</span></span><span>
  </span><span><span class="hljs-keyword">end</span></span><span>
  parallel.waitForAny(renderUI, updateEvents)
</span><span><span class="hljs-keyword">end</span></span><span>

run()
</span></span></code></div></div></pre>
<hr data-start="5609" data-end="5612">
<h2 data-start="5614" data-end="5624">Roadmap</h2>
<ul data-start="5626" data-end="5804">
<li data-start="5626" data-end="5667">
<p data-start="5628" data-end="5667">Element containers for grouped layout</p>
</li>
<li data-start="5668" data-end="5704">
<p data-start="5670" data-end="5704">Animation and transition support</p>
</li>
<li data-start="5705" data-end="5733">
<p data-start="5707" data-end="5733">Style themes and presets</p>
</li>
<li data-start="5734" data-end="5768">
<p data-start="5736" data-end="5768">Focus cycling (tab navigation)</p>
</li>
<li data-start="5769" data-end="5804">
<p data-start="5771" data-end="5804">Scrollable containers and lists</p></li></ul><!--EndFragment-->
</body>
</html>