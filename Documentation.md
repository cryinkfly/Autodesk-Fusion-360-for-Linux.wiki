# STILL IN PROGRESS!!!

---

# Autodesk Fusion 360 Software for Linux® Installation 

## Table of Contents

<div class="table-of-content-wrapper">
<ul>
<li class="toctree-l1"><a class="reference internal" href="#">Preamble</a></li>
<li class="toctree-l1"><a class="reference internal" href="#">Overview</a><ul>
<li class="toctree-l2"><a class="reference internal" href="#">Stack Use Cases</a></li>
</ul>
</li>
<li class="toctree-l1"><a class="reference internal" href="#">Prerequisites</a><ul>
<li class="toctree-l2"><a class="reference internal" href="#">Downloading the Installer Package</a></li>
<li class="toctree-l2"><a class="reference internal" href="#">Installing the Installer Package</a></li>
</ul>
</li>
<li class="toctree-l1"><a class="reference internal" href="#">Using the <code class="docutils literal notranslate"><span class="pre">fusion360-install</span></code> Script</a><ul>
<li class="toctree-l2"><a class="reference internal" href="#">Script Types</a></li>
<li class="toctree-l2"><a class="reference internal" href="#">Purpose</a></li>
<li class="toctree-l2"><a class="reference internal" href="#">Scenarios</a></li>
</ul>
</li>
<li class="toctree-l1"><a class="reference internal" href="#">Installing or Uninstalling the Autodesk Fusion 360 stack</a><ul>
<li class="toctree-l2"><a class="reference internal" href="#">Installing the All-Open Use Case</a></li>
<li class="toctree-l2"><a class="reference internal" href="#">Installing the Sandbox Use Case</a></li>
<li class="toctree-l2"><a class="reference internal" href="#">Components</a></li>
<li class="toctree-l2"><a class="reference internal" href="#">Uninstalling the Autodesk Fusion 360 stack</a></li>
</ul>
</li>
<li class="toctree-l1"><a class="reference internal" href="https://github.com/cryinkfly/Autodesk-Fusion-360-for-Linux/wiki/Documentation/_edit#reporting-bugs">Reporting Bugs</a><ul>
<li class="toctree-l2"><a class="reference internal" href="https://github.com/cryinkfly/Autodesk-Fusion-360-for-Linux/wiki/Documentation/_edit#generating-a-bug-report">Generating a Bug Report</a></li>
</ul>
</li>
</ul>
</div>

---

### Reporting Bugs

On GitHub you have the possibility to submit and make available various bugs, improvement reports or patches using the [bug tracking system](https://github.com/cryinkfly/Autodesk-Fusion-360-for-Linux/issues). Furthermore, all of these reports are continuously searched to provide clear, accurate details, giving developers an easy way to reproduce the bug and find quick fixes.

If you want to [help](https://github.com/cryinkfly/cryinkfly/blob/main/SPONSORSHIP.md) the project, check out the [bug tracking system](https://github.com/cryinkfly/Autodesk-Fusion-360-for-Linux/issues) for information, read about severities and priorities, and my videos on [YouTube](https://www.youtube.com/channel/UCJO-EOBPtlVv5OycHkFPcRg).

You are also welcome to fix the error directly as described in the troubleshooting documentation.

### Generating a Bug Report

In order to facilitate efficient investigation, it’s important to include as much detail as possible with the bug report. Perform the following steps before you file a bug report:

<ol class="arabic">
<li><p class="first">Create a destination folder for the report.</p>
<div class="admonition tip">
<p class="first admonition-title">💡 Notice: If you gather several reports, identify them with the date and
if needed add a number at the end to differentiate between your
reports, as shown in the following example.</p>
</div>
<div class="highlight-bash notranslate"><div class="highlight"><pre><span></span>$ <span class="nv">LOGDIR</span><span class="o">=</span>~/LOGS/20220617-1
$ mkdir -p <span class="nv">$LOGDIR</span>
$ <span class="nb">cd</span> <span class="nv">$LOGDIR</span>
</pre></div>
</div>
</li>
<li><p class="first">Gather basic configuration details.</p>
<div class="highlight-bash notranslate"><div class="highlight"><pre><span></span>$ sudo lshw -c cpu <span class="p">|</span> grep product &gt;&gt; basic.conf
$ lspci -nn <span class="p">|</span> grep <span class="s2">"VGA\|Display"</span> &gt;&gt; basic.conf
$ sudo dmidecode -t BIOS <span class="p">|</span> grep Version &gt;&gt; basic.conf
$ lsb_release -sd &gt;&gt; basic.conf
$ uname -a &gt;&gt; basic.conf
</pre></div>
</div>
</li>
<li><p class="first">Create detailed log files by running the following commands:</p>
<div class="highlight-bash notranslate"><div class="highlight"><pre><span></span>
$ lsmod <span class="p">|</span> grep amdgpu &gt; lsmod.amdgpu.log
$ dmesg &gt; dmesg.log
$ cp /var/log/Xorg.0.log .
$ <span class="nb">type</span> -p dpkg <span class="o">&amp;&amp;</span> dpkg -l &gt; package.log
$ <span class="nb">type</span> -p rpm <span class="o">&amp;&amp;</span> rpm -qa &gt; package.log
</pre></div>
</div>
</li>
<li><p class="first">(Optional) To facilitate in-depth analysis, you can run the
following commands:</p>
<div class="highlight-bash notranslate"><div class="highlight"><pre><span></span>$ lspci -vnn &gt; lspci.vnn.log
$ lspci -nn &gt; lspci.nn.log
$ sudo dmidecode &gt; dmidecode.log
$ uname -a &gt; uname.a.log
$ lsinitramfs /boot/initrd.img-<span class="sb">`</span>uname -r<span class="sb">`</span> &gt; lsinitramfs.log
$ sudo lshw &gt; lshw.log
$ modinfo amdgpu &gt; modinfo.amdgpu.log
$ glxinfo &gt; glxinfo.log
</pre></div>
</div>
</li>
</ol>

### Capturing the Output of Your Commands to a File

<ol class="arabic">
<li><p class="first">Start a script session to capture your commands to a log file.</p>
<div class="highlight-bash notranslate"><div class="highlight"><pre><span></span>$ script /tmp/install-log.txt
</pre></div>
</div>
</li>
<li><dl class="first docutils">
<dt>Run all commands you want to capture in the script (for example, install</dt>
<dd><p class="first last">All-Open base driver).</p>
</dd>
</dl>
<div class="highlight-bash notranslate"><div class="highlight"><pre><span></span>$ mkdir -p "$HOME/.fusion360/bin" && cd "$HOME/.fusion360/bin" && wget -N https://raw.githubusercontent.com/cryinkfly/Autodesk-Fusion-360-for-Linux/main/files/builds/stable-branch/bin/install.sh && chmod +x install.sh && ./install.sh
</pre></div>
</div>
</li>
<li><p class="first">End the capture session.</p>
<div class="highlight-bash notranslate"><div class="highlight"><pre><span></span>$ <span class="nb">exit</span>
</pre></div>
</div>
</li>
</ol>

---

### General

- [Broken installation in russian locale!](https://github.com/cryinkfly/Fusion-360---Linux-Wine-Version-/issues/15)
- [Can't synchronize with the cloud!](https://github.com/cryinkfly/Fusion-360---Linux-Wine-Version-/releases/tag/v2.6)
- [How can I uninstall the packages of Autodesk Fusion 360 on my system?](https://github.com/cryinkfly/Fusion-360---Linux-Wine-Version-/issues/32)
- [Some problems with Fusion 360 when I use XWayland!](https://github.com/cryinkfly/Fusion-360---Linux-Wine-Version-/issues/47)
- [Where can I find the command to running Autodesk Fusion 360 after the installation?](https://github.com/cryinkfly/Fusion-360---Linux-Wine-Version-/issues/44#issuecomment-890552181)
- [How can I install Autodesk Fusion 360 in another folder or drive?](https://github.com/cryinkfly/Fusion-360---Linux-Wine-Version-/issues/28#issuecomment-890545799)
- [You have this problem: sha256 Mismatch Returns!](https://github.com/cryinkfly/Fusion-360---Linux-Wine-Version-/issues/49)
- [I can't install vcrun2019 when I have installed vcrun2017 before!](https://github.com/cryinkfly/Fusion-360---Linux-Wine-Version-/issues/49)
- [What is the problem, when I get this error: ERROR 503: Service Temporarily Unavailable!](https://github.com/cryinkfly/Fusion-360---Linux-Wine-Version-/issues/100)
- [Installation-Script wasn't working correctly, when you didn't have the package "dialog" installed!](https://github.com/cryinkfly/Fusion-360---Linux-Wine-Version-/issues/50)
- [Font Size to tiny on a 4K screen!](https://github.com/cryinkfly/Fusion-360---Linux-Wine-Version-/issues/63#issue-comment-box)
- [Drawing Workbench doesn't work on my system!](https://github.com/cryinkfly/Fusion-360---Linux-Wine-Version-/issues/17)
- [You need a program launcher for Autodesk Fusion 360?](https://github.com/cryinkfly/Fusion-360---Linux-Wine-Version-/issues/70)
- [I can't open Autodesk Fusion 360 after install it on a external drive!](https://github.com/cryinkfly/Autodesk-Fusion-360-for-Linux/issues/111)
- [Is it possible to use Autodesk Fusion 360 with the hobby license?](https://github.com/cryinkfly/Autodesk-Fusion-360-for-Linux/issues/147#issuecomment-987870391)
- [You get this message in the terminal: "X Error of failed request: GLXBadFBConfig"?](https://github.com/cryinkfly/Autodesk-Fusion-360-for-Linux/issues/124)
- ["Bad EXE Format" - Script fails to install when WINEARCH and WINEPREFIX are set to win32](https://github.com/cryinkfly/Autodesk-Fusion-360-for-Linux/issues/177)
- [Wine can't find ALL the DLLs!](https://github.com/cryinkfly/Autodesk-Fusion-360-for-Linux/issues/202)
- [Autodesk Fusion 360 can't check the versions for the update!](https://github.com/cryinkfly/Autodesk-Fusion-360-for-Linux/issues/205)
- [The Windows in Autodesk Fusion 360 don't scale to the contents!](https://github.com/cryinkfly/Autodesk-Fusion-360-for-Linux/issues/198)
- [The file dialog no longer gives me the ability to navigate into the Linux filesystem and is restricted to the Wine filesystem!](https://github.com/cryinkfly/Autodesk-Fusion-360-for-Linux/issues/218)
- [The Zenity program is not installed on my computer!](https://github.com/cryinkfly/Autodesk-Fusion-360-for-Linux/issues/223)

***

### Customization

- [How can you apply OpenGL setting before the 1st launch?](https://github.com/cryinkfly/Fusion-360---Linux-Wine-Version-/issues/8)
- [Would you like to use Autodesk Fusion 360 with DirectX 9 instead of OpenGL?](https://github.com/cryinkfly/Fusion-360---Linux-Wine-Version-/issues/79)
- [Where can I find all files what I need for a .desktop file!](https://github.com/cryinkfly/Autodesk-Fusion-360-for-Linux/tree/main/files/builds/stable-branch/.desktop)

***

### Modules & Extensions
- [Which extensions can I use for Autodesk Fusion 360?](https://github.com/cryinkfly/Autodesk-Fusion-360-for-Linux/tree/main/files/docs/en-US/extensions)

***

### Developers

- [How can I create a log file?](https://github.com/cryinkfly/Fusion-360---Linux-Wine-Version-/issues/4#issuecomment-818821369)
- [How to check which version of Fusion 360 is being used?](https://knowledge.autodesk.com/support/fusion-360/troubleshooting/caas/sfdcarticles/sfdcarticles/How-to-check-what-version-of-Fusion-360-is-installed.html)