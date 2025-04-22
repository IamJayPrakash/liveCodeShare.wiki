<html>
<body>
<!--StartFragment--><p data-start="161" data-end="457" class="">LiveCodeShare is a real-time collaborative code-sharing platform built using <strong data-start="238" data-end="249">Next.js</strong>, <strong data-start="251" data-end="265">TypeScript</strong>, <strong data-start="267" data-end="283">Tailwind CSS</strong>, <strong data-start="285" data-end="302">Monaco Editor</strong>, <strong data-start="304" data-end="317">Socket.IO</strong>, and <strong data-start="323" data-end="334">Node.js</strong>. This wiki provides detailed documentation and guidance to help contributors and users understand and extend the platform.</p>
<hr data-start="459" data-end="462" class="">
<h2 data-start="464" data-end="486" class="">🚀 Project Overview</h2>
<p data-start="488" data-end="524" class="">LiveCodeShare enables developers to:</p>
<ul data-start="525" data-end="761">
<li data-start="525" data-end="570" class="">
<p data-start="527" data-end="570" class="">Share and collaborate on code in real-time.</p>
</li>
<li data-start="571" data-end="616" class="">
<p data-start="573" data-end="616" class="">Choose from multiple programming languages.</p>
</li>
<li data-start="617" data-end="698" class="">
<p data-start="619" data-end="698" class="">Get started instantly without authentication (optional login support included).</p>
</li>
<li data-start="699" data-end="761" class="">
<p data-start="701" data-end="761" class="">Experience a lightweight and developer-friendly environment.</p>
</li>
</ul>
<p data-start="763" data-end="862" class="">🔗 GitHub Repository: <a data-start="785" data-end="862" rel="noopener" target="_new" class="" href="https://github.com/IamJayPrakash/liveCodeShare">IamJayPrakash/liveCodeShare</a></p>
<p data-start="864" data-end="889" class="">🔴 Live Demo: Coming Soon</p>
<hr data-start="891" data-end="894" class="">
<h2 data-start="896" data-end="912" class="">🧩 Tech Stack</h2>
<div class="group pointer-events-none relative flex justify-center *:pointer-events-auto"><span class="pointer-events-none absolute start-full top-4 z-10 hidden h-full w-fit ps-2 md:block" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary pointer-events-auto rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span><div class="tableContainer horzScrollShadows relative">
Layer | Technology
-- | --
Frontend | Next.js, TypeScript, Tailwind CSS
Code Editor | Monaco Editor
Real-time Sync | Socket.IO
Backend | Node.js, Express
Auth | NextAuth / Firebase (Optional)
Hosting | Vercel (Frontend), Render / Railway (Backend)

</div></div>
<hr data-start="1378" data-end="1381" class="">
<h2 data-start="1383" data-end="1405" class="">📂 Folder Structure</h2>
<pre class="overflow-visible!" data-start="1407" data-end="1894"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">csharp</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>liveCodeShare/
├── app/                  </span><span><span class="hljs-meta"># Next.js App Router</span></span><span>
├── components/           </span><span><span class="hljs-meta"># UI components (Buttons, Editor, etc.)</span></span><span>
├── lib/                  </span><span><span class="hljs-meta"># Utility functions</span></span><span>
├── socket/               </span><span><span class="hljs-meta"># Client-side Socket.IO logic</span></span><span>
├── server/               </span><span><span class="hljs-meta"># Express server (real-time logic)</span></span><span>
├── styles/               </span><span><span class="hljs-meta"># Global Tailwind styles</span></span><span>
├── </span><span><span class="hljs-keyword">public</span></span><span>/               </span><span><span class="hljs-meta"># Static assets</span></span><span>
├── tests/                </span><span><span class="hljs-meta"># Unit/Integration tests</span></span><span>
├── .github/              </span><span><span class="hljs-meta"># GitHub workflows</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1896" data-end="1899" class="">
<h2 data-start="1901" data-end="1920" class="">📖 Wiki Sections</h2>
<ul data-start="1922" data-end="2692">
<li data-start="1922" data-end="2010" class="">
<p data-start="1924" data-end="2010" class=""><a data-start="1924" data-end="2010" rel="noopener" target="_new" class="" href="https://github.com/IamJayPrakash/liveCodeShare/wiki/Getting-Started">Getting Started</a></p>
</li>
<li data-start="2011" data-end="2111" class="">
<p data-start="2013" data-end="2111" class=""><a data-start="2013" data-end="2111" rel="noopener" target="_new" class="" href="https://github.com/IamJayPrakash/liveCodeShare/wiki/Architecture-Overview">Architecture Overview</a></p>
</li>
<li data-start="2112" data-end="2206" class="">
<p data-start="2114" data-end="2206" class=""><a data-start="2114" data-end="2206" rel="noopener" target="_new" class="" href="https://github.com/IamJayPrakash/liveCodeShare/wiki/Setup-Instructions">Setup Instructions</a></p>
</li>
<li data-start="2207" data-end="2313" class="">
<p data-start="2209" data-end="2313" class=""><a data-start="2209" data-end="2313" rel="noopener" target="_new" class="" href="https://github.com/IamJayPrakash/liveCodeShare/wiki/Real-time-Sync-Explained">Real-time Sync Explained</a></p>
</li>
<li data-start="2314" data-end="2412" class="">
<p data-start="2316" data-end="2412" class=""><a data-start="2316" data-end="2412" rel="noopener" target="_new" class="" href="https://github.com/IamJayPrakash/liveCodeShare/wiki/Code-Editor-Features">Code Editor Features</a></p>
</li>
<li data-start="2413" data-end="2503" class="">
<p data-start="2415" data-end="2503" class=""><a data-start="2415" data-end="2503" rel="noopener" target="_new" class="" href="https://github.com/IamJayPrakash/liveCodeShare/wiki/Deployment-Guide">Deployment Guide</a></p>
</li>
<li data-start="2504" data-end="2608" class="">
<p data-start="2506" data-end="2608" class=""><a data-start="2506" data-end="2608" rel="noopener" target="_new" class="" href="https://github.com/IamJayPrakash/liveCodeShare/wiki/Contributing-Guidelines">Contributing Guidelines</a></p>
</li>
<li data-start="2609" data-end="2692" class="">
<p data-start="2611" data-end="2692" class=""><a data-start="2611" data-end="2692" rel="noopener" target="_new" class="" href="https://github.com/IamJayPrakash/liveCodeShare/security/policy">Security Policy</a></p>
</li>
</ul>
<hr data-start="2694" data-end="2697" class="">
<h2 data-start="2699" data-end="2714" class="">🛡️ Security</h2>
<p data-start="2716" data-end="2860" class="">LiveCodeShare is built with secure practices and is regularly scanned using <a data-start="2792" data-end="2834" rel="noopener" target="_new" class="" href="https://github.com/github/codeql">CodeQL</a> for static code analysis.</p>
<p data-start="2862" data-end="2982" class="">🔒 Check out the <a data-start="2879" data-end="2960" rel="noopener" target="_new" class="" href="https://github.com/IamJayPrakash/liveCodeShare/security/policy">Security Policy</a> for more information.</p>
<hr data-start="2984" data-end="2987" class="">
<h2 data-start="2989" data-end="3002" class="">📬 Contact</h2>
<p data-start="3004" data-end="3194" class="">Have questions, ideas, or feedback? Reach out via <a data-start="3054" data-end="3124" rel="noopener" target="_new" class="" href="https://github.com/IamJayPrakash/liveCodeShare/issues">GitHub Issues</a> or connect on <a data-start="3139" data-end="3193" rel="noopener" target="_new" class="" href="https://www.linkedin.com/in/iamjayprakash/">LinkedIn</a>.</p><!--EndFragment-->
</body>
</html>LiveCodeShare is a real-time collaborative code-sharing platform built using Next.js, TypeScript, Tailwind CSS, Monaco Editor, Socket.IO, and Node.js. This wiki provides detailed documentation and guidance to help contributors and users understand and extend the platform.

🚀 Project Overview
LiveCodeShare enables developers to:

Share and collaborate on code in real-time.

Choose from multiple programming languages.

Get started instantly without authentication (optional login support included).

Experience a lightweight and developer-friendly environment.

🔗 GitHub Repository: [IamJayPrakash/liveCodeShare](https://github.com/IamJayPrakash/liveCodeShare)

🔴 Live Demo: Coming Soon

🧩 Tech Stack

Layer	Technology
Frontend	Next.js, TypeScript, Tailwind CSS
Code Editor	Monaco Editor
Real-time Sync	Socket.IO
Backend	Node.js, Express
Auth	NextAuth / Firebase (Optional)
Hosting	Vercel (Frontend), Render / Railway (Backend)
📂 Folder Structure
csharp
Copy
Edit
liveCodeShare/
├── app/                  # Next.js App Router
├── components/           # UI components (Buttons, Editor, etc.)
├── lib/                  # Utility functions
├── socket/               # Client-side Socket.IO logic
├── server/               # Express server (real-time logic)
├── styles/               # Global Tailwind styles
├── public/               # Static assets
├── tests/                # Unit/Integration tests
├── .github/              # GitHub workflows
📖 Wiki Sections
[Getting Started](https://github.com/IamJayPrakash/liveCodeShare/wiki/Getting-Started)

[Architecture Overview](https://github.com/IamJayPrakash/liveCodeShare/wiki/Architecture-Overview)

[Setup Instructions](https://github.com/IamJayPrakash/liveCodeShare/wiki/Setup-Instructions)

[Real-time Sync Explained](https://github.com/IamJayPrakash/liveCodeShare/wiki/Real-time-Sync-Explained)

[Code Editor Features](https://github.com/IamJayPrakash/liveCodeShare/wiki/Code-Editor-Features)

[Deployment Guide](https://github.com/IamJayPrakash/liveCodeShare/wiki/Deployment-Guide)

[Contributing Guidelines](https://github.com/IamJayPrakash/liveCodeShare/wiki/Contributing-Guidelines)

[Security Policy](https://github.com/IamJayPrakash/liveCodeShare/security/policy)

🛡️ Security
LiveCodeShare is built with secure practices and is regularly scanned using [CodeQL](https://github.com/github/codeql) for static code analysis.

🔒 Check out the [Security Policy](https://github.com/IamJayPrakash/liveCodeShare/security/policy) for more information.

📬 Contact
Have questions, ideas, or feedback? Reach out via [GitHub Issues](https://github.com/IamJayPrakash/liveCodeShare/issues) or connect on [LinkedIn](https://www.linkedin.com/in/iamjayprakash/).