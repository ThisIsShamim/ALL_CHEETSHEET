<!DOCTYPE html>
<html lang="en"><head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>CTF Services Cheatsheet</title>
<style>
  :root{color-scheme:light dark;}
  body{max-width:900px;margin:0 auto;padding:32px 20px;
    font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Helvetica,Arial,sans-serif;
    line-height:1.6;color:#1f2328;background:#ffffff;}
  @media (prefers-color-scheme: dark){
    body{color:#e6edf3;background:#0d1117;}
    h1,h2,h3{border-color:#30363d!important;}
    code{background:#6e768166;}
    pre{background:#161b22!important;border:1px solid #30363d;}
    table th,table td{border-color:#30363d!important;}
    table tr:nth-child(2n){background:#161b22;}
    a{color:#4493f8;}
    blockquote{color:#9198a1;border-color:#30363d;}
    hr{background:#30363d;}
  }
  h1,h2,h3{font-weight:600;line-height:1.25;margin-top:24px;margin-bottom:16px;}
  h1{font-size:2em;border-bottom:1px solid #d0d7de;padding-bottom:.3em;}
  h2{font-size:1.5em;border-bottom:1px solid #d0d7de;padding-bottom:.3em;}
  h3{font-size:1.25em;}
  a{color:#0969da;text-decoration:none;}
  a:hover{text-decoration:underline;}
  code{font-family:ui-monospace,SFMono-Regular,"SF Mono",Consolas,monospace;
    font-size:85%;background:#afb8c133;padding:.2em .4em;border-radius:6px;}
  pre{background:#f6f8fa;padding:16px;border-radius:6px;overflow:auto;}
  pre code{background:none;padding:0;font-size:85%;}
  table{border-collapse:collapse;width:100%;margin:16px 0;display:block;overflow:auto;}
  table th,table td{border:1px solid #d0d7de;padding:6px 13px;}
  table th{font-weight:600;}
  table tr:nth-child(2n){background:#f6f8fa;}
  blockquote{color:#59636e;border-left:.25em solid #d0d7de;padding:0 1em;margin:0;}
  hr{height:1px;background:#d0d7de;border:0;margin:24px 0;}
  ul,ol{padding-left:2em;}
</style></head>
<body>
<h1 id="ctf-services-enumeration-exploitation-cheatsheet">🛡️ CTF Services Enumeration &amp; Exploitation Cheatsheet</h1>
<blockquote>
<p>Common port/service gula open pele ki korbe, kivabe enumerate korbe, ar
auth/password badha ashle credential kemne acquire korbe — ekhanে shob.
Practice/CTF (TryHackMe, HTB, OverTheWire) ar authorized pentest-er jonno.</p>
</blockquote>
<p><strong>Legend:</strong> <code>TARGET</code> = victim IP · <code>WORDLIST</code> = <code>/usr/share/wordlists/rockyou.txt</code></p>
<hr />
<h2 id="table-of-contents">📑 Table of Contents</h2>
<ul>
<li><a href="#0-recon--shuru-ekhane">0. Recon — shuru ekhane</a></li>
<li><a href="#21--ftp">21 — FTP</a></li>
<li><a href="#22--ssh">22 — SSH</a></li>
<li><a href="#23--telnet">23 — Telnet</a></li>
<li><a href="#25--smtp">25 — SMTP</a></li>
<li><a href="#53--dns">53 — DNS</a></li>
<li><a href="#80--443--https">80 / 443 — HTTP(S)</a></li>
<li><a href="#110--143--pop3--imap">110 / 143 — POP3 / IMAP</a></li>
<li><a href="#139--445--smb">139 / 445 — SMB</a></li>
<li><a href="#161--snmp">161 — SNMP</a></li>
<li><a href="#389--ldap">389 — LDAP</a></li>
<li><a href="#1433--mssql">1433 — MSSQL</a></li>
<li><a href="#2049--nfs">2049 — NFS</a></li>
<li><a href="#3306--mysql">3306 — MySQL</a></li>
<li><a href="#3389--rdp">3389 — RDP</a></li>
<li><a href="#5432--postgresql">5432 — PostgreSQL</a></li>
<li><a href="#5900--vnc">5900 — VNC</a></li>
<li><a href="#6379--redis">6379 — Redis</a></li>
<li><a href="#-credential-acquisition-sob-jaygar-jonno">🔑 Credential Acquisition (sob-jaygar jonno)</a></li>
<li><a href="#-hash-cracking">🧩 Hash Cracking</a></li>
<li><a href="#-default-credentials">📜 Default Credentials</a></li>
</ul>
<hr />
<h2 id="0-recon-shuru-ekhane">0. Recon — shuru ekhane</h2>
<div class="codehilite"><pre><span></span><code><span class="c1"># fast full-port scan</span>
nmap<span class="w"> </span>-p-<span class="w"> </span>--min-rate<span class="w"> </span><span class="m">5000</span><span class="w"> </span>-T4<span class="w"> </span>TARGET<span class="w"> </span>-oN<span class="w"> </span>ports.txt

<span class="c1"># open port gula te version + default scripts</span>
nmap<span class="w"> </span>-sC<span class="w"> </span>-sV<span class="w"> </span>-p<span class="w"> </span><span class="m">21</span>,22,80,445<span class="w"> </span>TARGET<span class="w"> </span>-oN<span class="w"> </span>services.txt

<span class="c1"># UDP (SNMP, DNS miss korona)</span>
sudo<span class="w"> </span>nmap<span class="w"> </span>-sU<span class="w"> </span>--top-ports<span class="w"> </span><span class="m">20</span><span class="w"> </span>TARGET

<span class="c1"># vuln scan</span>
nmap<span class="w"> </span>--script<span class="w"> </span>vuln<span class="w"> </span>-p<span class="w"> </span>&lt;ports&gt;<span class="w"> </span>TARGET
</code></pre></div>

<p><strong>Rule:</strong> protita open service-er <strong>version note koro</strong> → <code>searchsploit &lt;service&gt; &lt;version&gt;</code> → known exploit ache kina dekho.</p>
<hr />
<h2 id="21-ftp">21 — FTP</h2>
<p><strong>Enumerate:</strong></p>
<div class="codehilite"><pre><span></span><code>nmap<span class="w"> </span>-sV<span class="w"> </span>--script<span class="w"> </span>ftp-*<span class="w"> </span>-p21<span class="w"> </span>TARGET
</code></pre></div>

<p><strong>Anonymous login (always try first):</strong></p>
<div class="codehilite"><pre><span></span><code>ftp<span class="w"> </span>TARGET<span class="w">        </span><span class="c1"># user: anonymous | pass: (blank/anonymous)</span>
<span class="c1"># bhitore:</span>
ls<span class="w"> </span>-la<span class="w"> </span><span class="p">;</span><span class="w"> </span>binary<span class="w"> </span><span class="p">;</span><span class="w"> </span>get<span class="w"> </span>&lt;file&gt;<span class="w"> </span><span class="p">;</span><span class="w"> </span>mget<span class="w"> </span>*<span class="w"> </span><span class="p">;</span><span class="w"> </span>put<span class="w"> </span>shell.php
</code></pre></div>

<p><strong>Known exploit example:</strong> vsftpd 2.3.4 → backdoor (instant root) → <code>searchsploit vsftpd</code></p>
<p><strong>Password badha?</strong> → brute force:</p>
<div class="codehilite"><pre><span></span><code>hydra<span class="w"> </span>-L<span class="w"> </span>users.txt<span class="w"> </span>-P<span class="w"> </span>WORDLIST<span class="w"> </span>ftp://TARGET
</code></pre></div>

<hr />
<h2 id="22-ssh">22 — SSH</h2>
<p><strong>Enumerate:</strong></p>
<div class="codehilite"><pre><span></span><code>nmap<span class="w"> </span>-sV<span class="w"> </span>--script<span class="w"> </span>ssh-auth-methods,ssh2-enum-algos<span class="w"> </span>-p22<span class="w"> </span>TARGET
</code></pre></div>

<p><strong>Access:</strong></p>
<div class="codehilite"><pre><span></span><code>ssh<span class="w"> </span>user@TARGET<span class="w">                      </span><span class="c1"># password login</span>
ssh<span class="w"> </span>-i<span class="w"> </span>id_rsa<span class="w"> </span>user@TARGET<span class="w">            </span><span class="c1"># key login (chmod 600 id_rsa age)</span>
</code></pre></div>

<p><strong>Password/key badha?</strong></p>
<div class="codehilite"><pre><span></span><code><span class="c1"># password brute force</span>
hydra<span class="w"> </span>-l<span class="w"> </span>user<span class="w"> </span>-P<span class="w"> </span>WORDLIST<span class="w"> </span>ssh://TARGET<span class="w"> </span>-t<span class="w"> </span><span class="m">4</span>

<span class="c1"># passphrase-protected private key crack</span>
ssh2john<span class="w"> </span>id_rsa<span class="w"> </span>&gt;<span class="w"> </span>key.hash
john<span class="w"> </span>--wordlist<span class="o">=</span>WORDLIST<span class="w"> </span>key.hash
john<span class="w"> </span>--show<span class="w"> </span>key.hash
</code></pre></div>

<blockquote>
<p>Note: SSH brute force slow + fail2ban thakte pare। Key/credential onno jayga (FTP, web, SMB) theke pele preferred।</p>
</blockquote>
<hr />
<h2 id="23-telnet">23 — Telnet</h2>
<div class="codehilite"><pre><span></span><code>nmap<span class="w"> </span>-sV<span class="w"> </span>--script<span class="w"> </span>telnet-*<span class="w"> </span>-p23<span class="w"> </span>TARGET
telnet<span class="w"> </span>TARGET<span class="w">              </span><span class="c1"># default/weak creds try</span>
hydra<span class="w"> </span>-L<span class="w"> </span>users.txt<span class="w"> </span>-P<span class="w"> </span>WORDLIST<span class="w"> </span>telnet://TARGET
</code></pre></div>

<p>Plaintext protocol — traffic sniff koreo creds pawa jay।</p>
<hr />
<h2 id="25-smtp">25 — SMTP</h2>
<p><strong>User enumeration (valid username ber kora):</strong></p>
<div class="codehilite"><pre><span></span><code>nmap<span class="w"> </span>--script<span class="w"> </span>smtp-enum-users,smtp-commands<span class="w"> </span>-p25<span class="w"> </span>TARGET
smtp-user-enum<span class="w"> </span>-M<span class="w"> </span>VRFY<span class="w"> </span>-U<span class="w"> </span>users.txt<span class="w"> </span>-t<span class="w"> </span>TARGET
</code></pre></div>

<p>Paowa username gula SSH/FTP/web brute force-e kaje debe।</p>
<hr />
<h2 id="53-dns">53 — DNS</h2>
<div class="codehilite"><pre><span></span><code><span class="c1"># zone transfer (pura domain dump)</span>
dig<span class="w"> </span>axfr<span class="w"> </span>@TARGET<span class="w"> </span>domain.thm
<span class="c1"># subdomain brute</span>
dnsenum<span class="w"> </span>domain.thm
gobuster<span class="w"> </span>dns<span class="w"> </span>-d<span class="w"> </span>domain.thm<span class="w"> </span>-w<span class="w"> </span>subdomains.txt
</code></pre></div>

<p><code>/etc/hosts</code>-e <code>TARGET domain.thm</code> add korte bhulo na।</p>
<hr />
<h2 id="80-443-https">80 / 443 — HTTP(S)</h2>
<p><strong>Enumerate:</strong></p>
<div class="codehilite"><pre><span></span><code>whatweb<span class="w"> </span>http://TARGET
nikto<span class="w"> </span>-h<span class="w"> </span>http://TARGET
<span class="c1"># directory brute force</span>
gobuster<span class="w"> </span>dir<span class="w"> </span>-u<span class="w"> </span>http://TARGET<span class="w"> </span>-w<span class="w"> </span>/usr/share/wordlists/dirb/common.txt<span class="w"> </span>-x<span class="w"> </span>php,txt,html
feroxbuster<span class="w"> </span>-u<span class="w"> </span>http://TARGET
<span class="c1"># vhost / subdomain</span>
gobuster<span class="w"> </span>vhost<span class="w"> </span>-u<span class="w"> </span>http://TARGET<span class="w"> </span>-w<span class="w"> </span>subdomains.txt
</code></pre></div>

<p><strong>Check korbe:</strong> <code>robots.txt</code>, page source (Ctrl+U), <code>/admin</code>, default creds, CMS version (<code>searchsploit</code>)।</p>
<p><strong>Login form brute force (hydra):</strong></p>
<div class="codehilite"><pre><span></span><code><span class="c1"># POST form — field name ar fail string form theke ber koro</span>
hydra<span class="w"> </span>-l<span class="w"> </span>admin<span class="w"> </span>-P<span class="w"> </span>WORDLIST<span class="w"> </span>TARGET<span class="w"> </span>http-post-form<span class="w"> </span><span class="se">\</span>
<span class="w">  </span><span class="s2">"/admin/:user=^USER^&amp;pass=^PASS^:F=invalid"</span>
</code></pre></div>

<ul>
<li>part1 = form <code>action=</code> | part2 = input der <code>name=</code> | part3 = <code>F=</code>fail-text (<code>S=</code>success-text)</li>
</ul>
<p><strong>Common web vulns:</strong> SQLi (<code>sqlmap -u "...?id=1"</code>), LFI (<code>?page=../../../../etc/passwd</code>), file upload → webshell, command injection।</p>
<hr />
<h2 id="110-143-pop3-imap">110 / 143 — POP3 / IMAP</h2>
<div class="codehilite"><pre><span></span><code>nmap<span class="w"> </span>-sV<span class="w"> </span>--script<span class="w"> </span>pop3-*,imap-*<span class="w"> </span>-p110,143<span class="w"> </span>TARGET
hydra<span class="w"> </span>-l<span class="w"> </span>user<span class="w"> </span>-P<span class="w"> </span>WORDLIST<span class="w"> </span>pop3://TARGET
</code></pre></div>

<p>Mailbox-e credential/flag thakte pare।</p>
<hr />
<h2 id="139-445-smb">139 / 445 — SMB</h2>
<p><strong>Enumerate (most important in CTF):</strong></p>
<div class="codehilite"><pre><span></span><code>enum4linux<span class="w"> </span>-a<span class="w"> </span>TARGET
smbclient<span class="w"> </span>-L<span class="w"> </span>//TARGET/<span class="w"> </span>-N<span class="w">              </span><span class="c1"># share list, no password</span>
nmap<span class="w"> </span>--script<span class="w"> </span>smb-enum-shares,smb-enum-users,smb-vuln-*<span class="w"> </span>-p445<span class="w"> </span>TARGET
</code></pre></div>

<p><strong>Share access:</strong></p>
<div class="codehilite"><pre><span></span><code>smbclient<span class="w"> </span>//TARGET/share<span class="w"> </span>-N<span class="w">            </span><span class="c1"># anonymous</span>
smbclient<span class="w"> </span>//TARGET/share<span class="w"> </span>-U<span class="w"> </span>user
<span class="c1"># bhitore: ls ; get &lt;file&gt; ; put &lt;file&gt;</span>
</code></pre></div>

<p><strong>Known exploits:</strong> EternalBlue (MS17-010) → <code>nmap --script smb-vuln-ms17-010</code>, SMBGhost।</p>
<p><strong>Password badha?</strong></p>
<div class="codehilite"><pre><span></span><code>hydra<span class="w"> </span>-L<span class="w"> </span>users.txt<span class="w"> </span>-P<span class="w"> </span>WORDLIST<span class="w"> </span>smb://TARGET
crackmapexec<span class="w"> </span>smb<span class="w"> </span>TARGET<span class="w"> </span>-u<span class="w"> </span>users.txt<span class="w"> </span>-p<span class="w"> </span>WORDLIST
<span class="c1"># hash pele pass-the-hash:</span>
crackmapexec<span class="w"> </span>smb<span class="w"> </span>TARGET<span class="w"> </span>-u<span class="w"> </span>user<span class="w"> </span>-H<span class="w"> </span>&lt;NTLM-hash&gt;
</code></pre></div>

<hr />
<h2 id="161-snmp-udp">161 — SNMP (UDP)</h2>
<div class="codehilite"><pre><span></span><code>snmpwalk<span class="w"> </span>-v2c<span class="w"> </span>-c<span class="w"> </span>public<span class="w"> </span>TARGET<span class="w">          </span><span class="c1"># 'public' = default community string</span>
onesixtyone<span class="w"> </span>-c<span class="w"> </span>communities.txt<span class="w"> </span>TARGET
snmp-check<span class="w"> </span>TARGET
</code></pre></div>

<p>SNMP-e prai username, process, config, even password leak hoy।</p>
<hr />
<h2 id="389-ldap">389 — LDAP</h2>
<div class="codehilite"><pre><span></span><code>nmap<span class="w"> </span>--script<span class="w"> </span>ldap-search<span class="w"> </span>-p389<span class="w"> </span>TARGET
ldapsearch<span class="w"> </span>-x<span class="w"> </span>-H<span class="w"> </span>ldap://TARGET<span class="w"> </span>-b<span class="w"> </span><span class="s2">"dc=domain,dc=thm"</span>
</code></pre></div>

<p>User/domain info dump — AD environment-e sona।</p>
<hr />
<h2 id="1433-mssql">1433 — MSSQL</h2>
<div class="codehilite"><pre><span></span><code>nmap<span class="w"> </span>--script<span class="w"> </span>ms-sql-info,ms-sql-empty-password<span class="w"> </span>-p1433<span class="w"> </span>TARGET
hydra<span class="w"> </span>-L<span class="w"> </span>users.txt<span class="w"> </span>-P<span class="w"> </span>WORDLIST<span class="w"> </span>mssql://TARGET
<span class="c1"># access:</span>
impacket-mssqlclient<span class="w"> </span>user:pass@TARGET
<span class="c1"># RCE: xp_cmdshell enable kore command run</span>
</code></pre></div>

<hr />
<h2 id="2049-nfs">2049 — NFS</h2>
<div class="codehilite"><pre><span></span><code>showmount<span class="w"> </span>-e<span class="w"> </span>TARGET<span class="w">                     </span><span class="c1"># exported share dekho</span>
mkdir<span class="w"> </span>/mnt/nfs<span class="w"> </span><span class="o">&amp;&amp;</span><span class="w"> </span>sudo<span class="w"> </span>mount<span class="w"> </span>-t<span class="w"> </span>nfs<span class="w"> </span>TARGET:/share<span class="w"> </span>/mnt/nfs
</code></pre></div>

<p><strong>root squash off</strong> thakle file ownership abuse kore privesc kora jay।</p>
<hr />
<h2 id="3306-mysql">3306 — MySQL</h2>
<div class="codehilite"><pre><span></span><code>nmap<span class="w"> </span>--script<span class="w"> </span>mysql-*<span class="w"> </span>-p3306<span class="w"> </span>TARGET
mysql<span class="w"> </span>-h<span class="w"> </span>TARGET<span class="w"> </span>-u<span class="w"> </span>root<span class="w"> </span>-p<span class="w">              </span><span class="c1"># default: root/(blank)</span>
hydra<span class="w"> </span>-l<span class="w"> </span>root<span class="w"> </span>-P<span class="w"> </span>WORDLIST<span class="w"> </span>mysql://TARGET
<span class="c1"># bhitore: show databases; use x; select * from users;</span>
</code></pre></div>

<p><code>users</code> table-e hash pele → john/hashcat।</p>
<hr />
<h2 id="3389-rdp">3389 — RDP</h2>
<div class="codehilite"><pre><span></span><code>nmap<span class="w"> </span>--script<span class="w"> </span>rdp-*<span class="w"> </span>-p3389<span class="w"> </span>TARGET
hydra<span class="w"> </span>-l<span class="w"> </span>administrator<span class="w"> </span>-P<span class="w"> </span>WORDLIST<span class="w"> </span>rdp://TARGET
xfreerdp<span class="w"> </span>/u:user<span class="w"> </span>/p:pass<span class="w"> </span>/v:TARGET<span class="w">      </span><span class="c1"># connect</span>
</code></pre></div>

<hr />
<h2 id="5432-postgresql">5432 — PostgreSQL</h2>
<div class="codehilite"><pre><span></span><code>hydra<span class="w"> </span>-l<span class="w"> </span>postgres<span class="w"> </span>-P<span class="w"> </span>WORDLIST<span class="w"> </span>postgres://TARGET
psql<span class="w"> </span>-h<span class="w"> </span>TARGET<span class="w"> </span>-U<span class="w"> </span>postgres<span class="w">              </span><span class="c1"># default postgres/postgres</span>
</code></pre></div>

<hr />
<h2 id="5900-vnc">5900 — VNC</h2>
<div class="codehilite"><pre><span></span><code>nmap<span class="w"> </span>--script<span class="w"> </span>vnc-*<span class="w"> </span>-p5900<span class="w"> </span>TARGET
hydra<span class="w"> </span>-P<span class="w"> </span>WORDLIST<span class="w"> </span>vnc://TARGET<span class="w">          </span><span class="c1"># VNC-te username lage na usually</span>
vncviewer<span class="w"> </span>TARGET:5900
</code></pre></div>

<hr />
<h2 id="6379-redis">6379 — Redis</h2>
<div class="codehilite"><pre><span></span><code>redis-cli<span class="w"> </span>-h<span class="w"> </span>TARGET<span class="w">                     </span><span class="c1"># prai no-auth!</span>
<span class="c1"># bhitore: INFO ; CONFIG GET dir ; KEYS *</span>
</code></pre></div>

<p>Unauth Redis → SSH key write ba webshell drop kore RCE।</p>
<hr />
<h2 id="credential-acquisition-sob-jaygar-jonno">🔑 Credential Acquisition (sob-jaygar jonno)</h2>
<h3 id="brute-force-tools">Brute force tools</h3>
<div class="codehilite"><pre><span></span><code><span class="c1"># hydra — general (protocol badle shudhu module)</span>
hydra<span class="w"> </span>-L<span class="w"> </span>users.txt<span class="w"> </span>-P<span class="w"> </span>WORDLIST<span class="w"> </span>&lt;proto&gt;://TARGET
<span class="c1"># proto: ssh, ftp, smb, mysql, rdp, http-post-form, http-get...</span>
hydra<span class="w"> </span>-l<span class="w"> </span>admin<span class="w"> </span>-P<span class="w"> </span>WORDLIST<span class="w"> </span>TARGET<span class="w"> </span>http-post-form<span class="w"> </span><span class="s2">"/login:u=^USER^&amp;p=^PASS^:F=fail"</span>

<span class="c1"># medusa (alternative)</span>
medusa<span class="w"> </span>-h<span class="w"> </span>TARGET<span class="w"> </span>-U<span class="w"> </span>users.txt<span class="w"> </span>-P<span class="w"> </span>WORDLIST<span class="w"> </span>-M<span class="w"> </span>ssh

<span class="c1"># crackmapexec — SMB/WinRM/MSSQL spray</span>
crackmapexec<span class="w"> </span>smb<span class="w"> </span>TARGET<span class="w"> </span>-u<span class="w"> </span>users.txt<span class="w"> </span>-p<span class="w"> </span>WORDLIST
</code></pre></div>

<h3 id="username-list-banano">Username list banano</h3>
<div class="codehilite"><pre><span></span><code><span class="c1"># web/source/SMTP theke paowa naam, ba:</span>
cewl<span class="w"> </span>http://TARGET<span class="w"> </span>-w<span class="w"> </span>custom_words.txt<span class="w">      </span><span class="c1"># site theke word scrape</span>
<span class="c1"># common: admin, root, user, &lt;company name&gt;, box-e paowa naam</span>
</code></pre></div>

<h3 id="credential-kothay-khuji-ctf">Credential kothay khuji (CTF)</h3>
<ul>
<li>FTP/SMB/NFS anonymous share-e config/backup file</li>
<li>Web page source, <code>robots.txt</code>, comments, <code>/backup</code>, <code>.git</code></li>
<li>Database <code>users</code> table</li>
<li>SNMP walk output</li>
<li>Downloaded file: <code>cat</code>, <code>strings</code>, <code>grep -ri pass</code></li>
<li>Stego image: <code>steghide</code>, <code>binwalk</code>, <code>exiftool</code></li>
<li>Reused password — ek jaygar pass onno service-e try koro!</li>
</ul>
<hr />
<h2 id="hash-cracking">🧩 Hash Cracking</h2>
<div class="codehilite"><pre><span></span><code><span class="c1"># hash type identify</span>
haiti<span class="w"> </span>&lt;hash&gt;<span class="w">            </span><span class="c1"># best, -m mode o dey</span>
hashid<span class="w"> </span>&lt;hash&gt;

<span class="c1"># hashcat</span>
hashcat<span class="w"> </span>-m<span class="w"> </span>&lt;mode&gt;<span class="w"> </span>-a<span class="w"> </span><span class="m">0</span><span class="w"> </span>hash.txt<span class="w"> </span>WORDLIST<span class="w"> </span>-r<span class="w"> </span>/usr/share/hashcat/rules/best64.rule
hashcat<span class="w"> </span>-m<span class="w"> </span>&lt;mode&gt;<span class="w"> </span>hash.txt<span class="w"> </span>--show

<span class="c1"># john</span>
john<span class="w"> </span>--wordlist<span class="o">=</span>WORDLIST<span class="w"> </span>hash.txt
john<span class="w"> </span>--show<span class="w"> </span>hash.txt
</code></pre></div>

<p><strong>Common <code>-m</code> modes:</strong> MD5=<code>0</code> · SHA1=<code>100</code> · SHA256=<code>1400</code> · sha512crypt<code>$6$</code>=<code>1800</code> · md5crypt<code>$1$</code>=<code>500</code> · bcrypt<code>$2*$</code>=<code>3200</code> · NTLM=<code>1000</code> · NetNTLMv2=<code>5600</code> · WPA=<code>22000</code> · SSH key=<code>22921</code></p>
<p><strong>Salted (salt alada):</strong> <code>hash:salt</code> format → sha1(pass.salt)=<code>110</code>, sha1(salt.pass)=<code>120</code>, md5(pass.salt)=<code>10</code>, md5(salt.pass)=<code>20</code></p>
<p><strong>Special converters (→ john hash):</strong></p>
<div class="codehilite"><pre><span></span><code>ssh2john<span class="w"> </span>id_rsa<span class="w"> </span>&gt;<span class="w"> </span>h<span class="w">       </span><span class="c1"># SSH private key passphrase</span>
zip2john<span class="w"> </span>file.zip<span class="w"> </span>&gt;<span class="w"> </span>h<span class="w">     </span><span class="c1"># zip password</span>
rar2john<span class="w"> </span>file.rar<span class="w"> </span>&gt;<span class="w"> </span>h
office2john<span class="w"> </span>file.docx<span class="w"> </span>&gt;<span class="w"> </span>h<span class="w"> </span><span class="c1"># Office doc</span>
</code></pre></div>

<hr />
<h2 id="default-credentials">📜 Default Credentials</h2>
<table>
<thead>
<tr>
<th>Service</th>
<th>Default</th>
</tr>
</thead>
<tbody>
<tr>
<td>MySQL</td>
<td><code>root</code> / (blank)</td>
</tr>
<tr>
<td>PostgreSQL</td>
<td><code>postgres</code> / <code>postgres</code></td>
</tr>
<tr>
<td>Tomcat</td>
<td><code>tomcat</code> / <code>tomcat</code>, <code>admin</code> / <code>admin</code></td>
</tr>
<tr>
<td>Jenkins</td>
<td><code>admin</code> / <code>admin</code></td>
</tr>
<tr>
<td>phpMyAdmin</td>
<td><code>root</code> / (blank)</td>
</tr>
<tr>
<td>Redis</td>
<td>(no auth)</td>
</tr>
<tr>
<td>SNMP</td>
<td>community <code>public</code> / <code>private</code></td>
</tr>
<tr>
<td>Router/IoT</td>
<td><code>admin</code> / <code>admin</code>, <code>admin</code> / <code>password</code></td>
</tr>
</tbody>
</table>
<blockquote>
<p>First try always: <strong>anonymous / default / blank</strong> → tarpor brute force। Ekta service-e paowa password <strong>onno service-e reuse</strong> kore dekho — CTF-e khub common।</p>
</blockquote>
<hr />
<h3 id="general-ctf-methodology">🧭 General CTF Methodology</h3>
<ol>
<li><strong>Scan</strong> — full port + version (<code>nmap -p- -sCV</code>)</li>
<li><strong>Enumerate</strong> — protita service, version note, anonymous/default try</li>
<li><strong>Search</strong> — <code>searchsploit &lt;version&gt;</code>, Google known CVE</li>
<li><strong>Acquire creds</strong> — anonymous → default → brute force → hash crack → reuse</li>
<li><strong>Access</strong> — login / exploit → foothold</li>
<li><strong>Loot &amp; pivot</strong> — file, creds, flag → next service</li>
<li><strong>Privesc</strong> — <code>linpeas.sh</code> / <code>winPEAS.exe</code> → root/SYSTEM</li>
</ol>
<hr />
<p><em>Made for learning. Only use on systems you own or are authorized to test.</em></p>
</body></html>