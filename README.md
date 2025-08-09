<h1>Task 1: Scan Your Local Network for Open Ports </h1>

<h2>🎯 Objective</h2>
<p>Perform a <strong>TCP SYN scan</strong> to detect open TCP ports on devices within your <strong>local network</strong> using <code>nmap</code>.</p>

<hr>

<h2>📖 What is a TCP SYN Scan?</h2>
<ul>
    <li>Also called a <strong>half-open scan</strong>.</li>
    <li>Sends a <strong>SYN</strong> packet to the target port.</li>
    <ul>
        <li><strong>Open Port</strong> → Target replies with <strong>SYN-ACK</strong>.</li>
        <li><strong>Closed Port</strong> → Target replies with <strong>RST</strong>.</li>
    </ul>
    <li>The handshake is <strong>not completed</strong>, making it faster and stealthier than a full TCP connect scan.</li>
</ul>

<hr>

<h2>🛠 Step 1: Identify Your Local Network Range</h2>
<p>Find your <strong>IP address</strong> and <strong>subnet mask</strong>.</p>

<p><strong>Linux / Mac:</strong></p>
<pre><code>ip addr show
</code></pre>
<p>or</p>
<pre><code>ifconfig
</code></pre>

<p><strong>Windows:</strong></p>
<pre><code>ipconfig
</code></pre>

<p><strong>Example Output:</strong></p>
<pre><code>IP Address: 192.168.1.10
Subnet Mask: 255.255.255.0 → CIDR: /24
Network Range: 192.168.1.0/24
</code></pre>

<hr>

<h2>🛠 Step 2: Install Nmap</h2>
<p><strong>Linux (Debian/Ubuntu):</strong></p>
<pre><code>sudo apt install nmap
</code></pre>

<p><strong>Windows:</strong> <a href="https://nmap.org/download.html">Download from Official Nmap Website</a></p>

<hr>

<h2>🛠 Step 3: Perform a TCP SYN Scan</h2>
<p>Basic scan of the entire subnet:</p>
<pre><code>sudo nmap -sS 192.168.1.0/24
</code></pre>

<p><strong>Command Breakdown:</strong></p>
<ul>
    <li><code>sudo</code> → Needed for raw packet sending.</li>
    <li><code>-sS</code> → TCP SYN scan mode.</li>
    <li><code>192.168.1.0/24</code> → Target network.</li>
</ul>

<hr>

<h2>🛠 Step 4: Scan Specific Ports</h2>
<pre><code>sudo nmap -sS -p 22,80,443 192.168.1.0/24
</code></pre>
<p><code>-p</code> → Define which ports to scan.</p>

<hr>

<h2>📊 Example Output</h2>
<pre><code>Nmap scan report for 192.168.1.5
PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
443/tcp  open  https
</code></pre>

<hr>

<hr>

<h2>⚡ Optional: Faster Scan</h2>
<pre><code>sudo nmap -sS -T4 192.168.1.0/24
</code></pre>
<p><code>-T4</code> → Speeds up scanning but increases detection chances.</p>

<hr>

<h2>✅ Summary</h2>
<ol>
    <li>Identified our <strong>local network range</strong>.</li>
    <li>Installed and used <strong>Nmap</strong>.</li>
    <li>Performed a <strong>TCP SYN scan</strong> to find open ports.</li>
</ol>
