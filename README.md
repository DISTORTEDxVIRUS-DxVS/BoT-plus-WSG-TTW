[Installation Guide - TTW WSG Phase 2.html](https://github.com/user-attachments/files/36283711/Installation.Guide.-.TTW.WSG.Phase.2.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>TTW WSG Phase 2 — Installation guide</title>
<style>
:root{color-scheme:light;--ink:#202b2b;--sub:#526361;--line:#dfe6dc;--code:#eef1ea}
*{box-sizing:border-box}body{margin:0;background:#f4f5f0;color:var(--ink);font-family:Segoe UI,system-ui,Arial,sans-serif;font-size:16px;line-height:1.6}
main{max-width:1100px;margin:32px auto;padding:42px 56px;background:#fff;border-radius:14px;box-shadow:0 6px 24px rgba(35,55,42,.07)}
h1{font-size:42px;margin:0;color:#213e32;line-height:1.14;letter-spacing:-1px}h2{font-size:26px;color:#294b3b;border-bottom:1px solid var(--line);padding-bottom:10px;margin-top:36px}
h1+h2{font-size:21px;color:var(--sub);font-weight:500;border:none;padding:0;margin:9px 0 20px}h3{font-size:19px;color:#345b47;margin-top:28px}
p,li{overflow-wrap:anywhere}a{color:#176848;text-decoration-thickness:1px;text-underline-offset:3px}a:hover{color:#0d3e29}
blockquote{background:#f1f6ef;border-left:4px solid #5e8d62;padding:10px 18px;margin:22px 0;color:#244331}blockquote p{margin:5px 0}
pre{padding:15px 18px;background:#172b23;color:#e7f5e5;overflow-x:auto;border-radius:8px;line-height:1.45;white-space:pre-wrap;overflow-wrap:anywhere}
code{font-family:Consolas,monospace;font-size:.9em;background:var(--code);border-radius:4px;padding:2px 5px;overflow-wrap:anywhere}pre code{color:inherit;background:none;padding:0;font-size:.9em}
table{border-collapse:collapse;width:100%;margin:17px 0;font-size:14px}th{background:#345a45;color:white;text-align:left;font-weight:600}
td,th{border:1px solid #dce5da;padding:10px;vertical-align:top;overflow-wrap:anywhere}tbody tr:nth-child(even){background:#f8faf6}td code{white-space:normal;overflow-wrap:anywhere}
hr{border:0;border-top:2px solid var(--line);margin:32px 0}ol,ul{padding-left:26px}li{margin:5px 0}strong{font-weight:650;color:#213e32}th strong{color:white}
@media(max-width:750px){main{margin:0;padding:22px;border-radius:0}h1{font-size:34px}table{font-size:12px}td,th{padding:6px}}
@media print{body{background:white}main{margin:0;padding:0;box-shadow:none}pre{background:#eef1ea;color:black}table,tr,pre,blockquote{break-inside:avoid}h2,h3{break-after:avoid}a{color:#254e3a}}
</style>
</head><body><main><h1 id="ttw-wsg-phase-2">TTW WSG Phase 2</h1>
<h2 id="private-wabbajack-installation-guide">Private Wabbajack installation guide</h2>
<p><strong>Version 0.1.1 | Tested 13 December 2026</strong></p>
<p>A Tale of Two Wastelands 3.4 modlist based on The Best of Times and Wasteland Survival Guide, including the installed WSG additions, compatibility patches, generated LOD and ultrawide configuration. This is a private local compilation, not an official release of either guide.</p>
<blockquote>
<p><strong>Important:</strong> Four components must be supplied after Wabbajack finishes. Do not launch the game until all four are present. Never install into or overwrite your existing MO2, Steam game directory, or Wabbajack program directory.</p>
</blockquote>
<h3 id="choose-your-installation-route">Choose your installation route</h3>
<ul>
<li><strong>Reinstalling with your existing verified files:</strong> Complete sections 1–3, follow 4A to reuse the verified local files, then follow sections 5–8. This is the fastest method and does not require reconverting TTW or MAC-TEN.</li>
<li><strong>Installing from scratch:</strong> Complete sections 1–3, follow 4B to generate or download the four components, then follow sections 5–8.</li>
</ul>
<h2 id="requirements-and-preparation">1. Requirements and preparation</h2>
<ul>
<li>Windows 10 or 11 (64-bit).</li>
<li>Owned English Steam copies of <strong>Fallout 3 GOTY</strong> and <strong>Fallout: New Vegas Ultimate</strong>, with all DLC. This pack was verified with Steam New Vegas 1.4.0.525; other storefront executables have not been tested with this package.</li>
<li>Clean supported game files. Do not uninstall, verify, patch or clean an existing working TTW installation just to install this pack; preserve it and use a separate clean copy.</li>
<li>Wabbajack (tested with v4.3.2.2), from <a href="https://www.wabbajack.org/">the official website</a>.</li>
<li>Nexus Mods and ModPub accounts if files need to be downloaded. Nexus Premium is optional; free accounts may require manual download confirmations.</li>
<li>An archive extractor such as 7-Zip. On a fresh PC, install the required official Visual C++ runtimes according to <a href="https://thebestoftimes.moddinglinked.com/setup.html">The Best of Times – Initial Setup</a>.</li>
<li>SSD recommended. Source downloads occupy about 19.75 GB, the Wabbajack-created installation about 46.28 GB, and the manual files another 18.5 GB. Allow <strong>150 GB free for a fresh installation</strong>, including extraction space and clean game copies as needed.</li>
</ul>
<p>Close Fallout, MO2 and active Root Builder sessions. On a new PC, install both owned games, open their original launchers once to initialise game settings, then close them. See <a href="https://thebestoftimes.moddinglinked.com/intro.html">The Best of Times – requirements</a>.</p>
<h2 id="installation-locations">2. Installation locations</h2>
<p><strong>Choose any writable drive</strong> (including C:, D:, E:, or another drive letter), provided the installation is outside <code>C:\Program Files (x86)</code>. Do not install in Program Files or other Windows-managed directories either. All paths below use <strong>X:</strong> as an example drive letter; replace X: with your actual drive letter. The games, download cache, and modlist may be on different drives if their paths are set correctly.</p>
<table>
<thead>
<tr>
<th>Purpose</th>
<th>Example location (replace X: with your chosen drive)</th>
</tr>
</thead>
<tbody>
<tr>
<td>Wabbajack launcher</td>
<td><code>X:\Modding\Wabbajack\Wabbajack.exe</code> (use the actual launcher filename in your folder)</td>
</tr>
<tr>
<td>Final package</td>
<td><code>X:\Modding\Wabbajack preparation\Compiler output\TTW WSG Phase 2.wabbajack</code></td>
</tr>
<tr>
<td>New Installation Location (example)</td>
<td><code>X:\Modding\TTW WSG Phase 2 - Reinstall</code></td>
</tr>
<tr>
<td>Verified Downloads Location (if available)</td>
<td><code>X:\Modding\Wabbajack preparation\Compiler downloads</code></td>
</tr>
<tr>
<td>Private manual file backups (if available)</td>
<td><code>X:\Modding\Wabbajack preparation\Manual post-install sources</code></td>
</tr>
<tr>
<td>Separate clean New Vegas copy (example)</td>
<td><code>X:\Modding\Wabbajack preparation\Stock game from owned archive\Fallout New Vegas</code></td>
</tr>
<tr>
<td>Fallout 3 source (example Steam library)</td>
<td><code>X:\SteamLibrary\steamapps\common\Fallout 3 goty</code></td>
</tr>
</tbody>
</table>
<p>Throughout this guide, <strong>INSTALL</strong> means your selected new Installation Location, e.g. <code>X:\Modding\TTW WSG Phase 2 - Reinstall</code>.</p>
<p>Choose a new empty directory on any suitable drive outside <code>C:\Program Files (x86)</code>. Keep the Wabbajack program, game, installation and downloads folders separate. Avoid other protected or Windows-managed folders such as Program Files, Documents and OneDrive. These are examples, not required folder names; locate the actual package, owned games, and any existing archive backups on your PC.</p>
<p>Do not use the preliminary package in “Machine-specific compile - not for fresh installs”. Use the final package listed above.</p>
<h2 id="install-using-wabbajack">3. Install using Wabbajack</h2>
<ol>
<li>Open Wabbajack and choose <strong>Install From Disk</strong>.</li>
<li>In <strong>Target Modlist</strong>, select the final <code>TTW WSG Phase 2.wabbajack</code> file.</li>
<li>Set <strong>Installation Location</strong> to your new, empty directory.</li>
<li>Set <strong>Downloads Location</strong> to the existing verified archive bank if rebuilding locally, or choose a separate downloads directory for a fresh install.</li>
<li>Start installation. Sign in to Nexus Mods when requested and complete any download prompts.</li>
<li>Let Wabbajack finish extracting and reconstructing the modlist. Confirm successful installation. <strong>Do not launch the game yet.</strong></li>
</ol>
<p>If you have the verified archive bank, it already contains the five ModPub archives. When prompted from scratch, download the exact requested files:</p>
<table>
<thead>
<tr>
<th>Required archive/version</th>
<th>Download</th>
</tr>
</thead>
<tbody>
<tr>
<td>ESP-less Tutorial Killer 2.0.0</td>
<td><a href="https://mod.pub/falloutnv/53/files">ModPub</a></td>
</tr>
<tr>
<td>The Golden Archive 1.0.0</td>
<td><a href="https://mod.pub/falloutnv/122/files">ModPub</a></td>
</tr>
<tr>
<td>YUPTTW 13.9.1</td>
<td><a href="https://mod.pub/ttw/133/files">TTW files</a></td>
</tr>
<tr>
<td>Stash Organizer 3.0.10</td>
<td><a href="https://mod.pub/falloutnv/4/files">ModPub</a></td>
</tr>
<tr>
<td>Stash Organizer INI 3.0.0</td>
<td><a href="https://mod.pub/falloutnv/4/files">ModPub</a></td>
</tr>
</tbody>
</table>
<p>Place the original untouched archives in Downloads Location, not in MO2's mod folders. The two Stash Organizer files share a download page: if the prompt repeats the INI version, distinguish them using the actual archive filenames. Do not substitute versions. If Wabbajack fails, correct the missing file and retry using the same locations.</p>
<p>Reference: <a href="https://wiki.wabbajack.org/user_documentation/Installing%20a%20Modlist.html">Wabbajack – Installing a Modlist</a>.</p>
<h2 id="complete-the-four-manual-components">4. Complete the four manual components</h2>
<p>Wabbajack creates four already-enabled placeholders in INSTALL\mods. Do not rename them, create duplicates or change their priority. Close the new MO2 while copying or generating files. Use <strong>either</strong> 4A <strong>or</strong> 4B.</p>
<h3 id="a.reuse-existing-verified-files-recommended-when-available">4A. Reuse existing verified files (recommended when available)</h3>
<p>Open:</p>
<pre><code>X:\Modding\Wabbajack preparation\Manual post-install sources
</code></pre>
<p>Copy the <strong>contents</strong> of each source folder into the corresponding existing destination mod inside INSTALL\mods. Do not copy the entire enclosing source directory, and leave source meta.ini files behind to preserve the placeholders' metadata.</p>
<table>
<thead>
<tr>
<th>Source folder</th>
<th>Destination under INSTALL\mods</th>
<th>Verified payload</th>
</tr>
</thead>
<tbody>
<tr>
<td>TTW 3.4 locally reconstructed Data</td>
<td><code>[NoDelete] Tale of Two Wastelands 3.4 - Install Here</code></td>
<td>288 files, 17.06 GiB</td>
</tr>
<tr>
<td>Simple Maps - TTW Compressed</td>
<td><code>[NoDelete] Simple Maps - TTW Compressed</code></td>
<td>Textures, 12 files</td>
</tr>
<tr>
<td>Root - TTW OGG Vorbis</td>
<td><code>[NoDelete] Root - TTW OGG Vorbis</code></td>
<td>Root, 2 DLLs</td>
</tr>
<tr>
<td>MAC-TEN FO3 TTW</td>
<td><code>[NoDelete] MAC-TEN FO3 TTW</code></td>
<td>meshes, 493 files</td>
</tr>
</tbody>
</table>
<p>The TTW files must be directly inside the destination, for example:</p>
<pre><code>INSTALL\mods\[NoDelete] Tale of Two Wastelands 3.4 - Install Here\
    Fallout3.esm
    TaleOfTwoWastelands.esm
    TaleOfTwoWastelands - Main.bsa
    TaleOfTwoWastelands - Textures.bsa
    ...remaining generated files and folders...
</code></pre>
<p>Do not introduce an extra Data or TTW folder. The original placeholder instruction text and meta.ini may remain. For the other three mods, check the layouts in section 4B. These verified local outputs are private to the owned installation; do not distribute them. Skip to section 5 when done.</p>
<h3 id="b.install-from-scratch">4B. Install from scratch</h3>
<p><strong>4B.1 — Tale of Two Wastelands 3.4</strong></p>
<ol>
<li>Sign into the <a href="https://mod.pub/ttw/133/files">official TTW files page</a> and manually download <strong>Tale of Two Wastelands 3.4</strong>, v3.4.0. Do not download the separate package intended for converting other mods.</li>
<li>Extract the official installer into its own directory outside INSTALL and the game folders, such as <code>X:\Modding\TTW 3.4 Installer</code>.</li>
<li>Close MO2. Run the extracted official TTW installer as administrator.</li>
<li>Confirm the clean owned Fallout 3 and Fallout: New Vegas source directories. Set the <strong>output</strong> to the existing placeholder, not to the physical Data directory of the game:</li>
</ol>
<pre><code>INSTALL\mods\[NoDelete] Tale of Two Wastelands 3.4 - Install Here
</code></pre>
<ol start="5">
<li>Wait for the conversion to finish. Audio encoding can take considerable time.</li>
<li>Check that the generated TTW and Fallout 3 masters and BSAs are directly inside the folder, as shown in 4A. Expect roughly 17 GiB of files.</li>
</ol>
<p>Wabbajack already includes <strong>YUPTTW 13.9.1</strong> as its own mod after the generated base, so do not install it again. Reference: <a href="https://thebestoftimes.moddinglinked.com/ttw.html">The Best of Times – TTW installation</a>, substituting this pack's placeholder for the example destination.</p>
<p><strong>4B.2 — Simple Maps – TTW Compressed</strong></p>
<ol>
<li>Open <a href="https://wastelandsurvival.guide/docs/ui">WSG – User Interface &amp; HUD</a> and find Simple Maps.</li>
<li>Download the second file: <strong>Simple Maps - TTW Compressed</strong>. The main Simple Maps TTW file is included.</li>
<li>Extract the Textures folder into the existing compressed-map placeholder, preserving the subdirectories.</li>
</ol>
<pre><code>INSTALL\mods\[NoDelete] Simple Maps - TTW Compressed\Textures\...
</code></pre>
<p>The compressed mod is already positioned to overwrite the base map mod. The Google Drive source was not accepted by Wabbajack's permitted archive sources, so this step must be done manually.</p>
<p><strong>4B.3 — Updated OGG Vorbis libraries</strong></p>
<ol>
<li>From <a href="https://mod.pub/ttw/133/files">the official TTW files page</a>, download <strong>Updated OGG Vorbis Files</strong>, v3.4.0, uploaded 13 June 2026.</li>
<li>Extract both DLLs into the Root subfolder of the enabled placeholder; create Root if necessary:</li>
</ol>
<pre><code>INSTALL\mods\[NoDelete] Root - TTW OGG Vorbis\Root\libvorbis.dll
INSTALL\mods\[NoDelete] Root - TTW OGG Vorbis\Root\libvorbisfile.dll
</code></pre>
<p>For this pack use the Root Builder folder rather than copying directly into the game root, so the files deploy and clear automatically.</p>
<p><strong>4B.4 — MAC-TEN FO3 TTW</strong></p>
<ol>
<li>With MO2 closed, open the included official converter:</li>
</ol>
<pre><code>INSTALL\Tools\MAC-TEN TTW Installer\Mac10 F3 TTW Install.exe
</code></pre>
<ol start="2">
<li>Verify that <code>Mac10Fallout3.mpi</code> is alongside it. The package includes the pinned installer and MAC-TEN FO3 TTW 5.0 MPI.</li>
<li>Run the installer, approve its administrator prompt if needed and select the clean owned Fallout 3 GOTY source, including all DLC. If it requests a New Vegas source, select the clean owned New Vegas copy.</li>
<li>Set the output to:</li>
</ol>
<pre><code>INSTALL\mods\[NoDelete] MAC-TEN FO3 TTW
</code></pre>
<ol start="5">
<li>Wait for completion, then check that the generated meshes folder is directly inside the placeholder (the verified payload contained 493 files):</li>
</ol>
<pre><code>INSTALL\mods\[NoDelete] MAC-TEN FO3 TTW\meshes\...
</code></pre>
<p>The required accompanying New Vegas MAC-TEN mod and its ordering are already included. Do not install it again. See <a href="https://www.nexusmods.com/newvegas/mods/90284">MAC-TEN author instructions</a>.</p>
<h2 id="connect-mo2-to-the-clean-game">5. Connect MO2 to the clean game</h2>
<p>Wabbajack detects Steam and remaps MO2's game path. <strong>Verify the detected location before launch.</strong></p>
<ul>
<li>On a fresh PC with a clean supported Steam install, the automatically detected path can normally remain unchanged.</li>
<li>If your physical Steam New Vegas folder already contains a previous TTW or modded installation, use a clean separate copy of your owned game instead. Example clean game root:</li>
</ul>
<pre><code>X:\Modding\Wabbajack preparation\Stock game from owned archive\Fallout New Vegas
</code></pre>
<p>Use only one active MO2/Root Builder session per game root. To correct the game path, change <strong>only the newly installed modlist's</strong> configuration:</p>
<ol>
<li>Close the new MO2 and make a backup of INSTALL\ModOrganizer.ini alongside it.</li>
<li>Open INSTALL\ModOrganizer.ini in a text editor. In [General], locate gamePath. For the example clean stock copy, the syntax is:</li>
</ol>
<pre><code class="language-ini">gamePath=@ByteArray(X:\\Modding\\Wabbajack preparation\\Stock game from owned archive\\Fallout New Vegas)
</code></pre>
<p>Keep the doubled backslashes and Qt syntax. Substitute the actual clean game path if different.</p>
<ol start="3">
<li>In [customExecutables], update Tale of Two Wastelands and Fallout Launcher binaries and their working directories, as well as NVSE's working directory. Use forward slashes in these values. For the example clean game (replace X: and the folder path with your actual game location):</li>
</ol>
<pre><code class="language-ini">1\binary=X:/Modding/Wabbajack preparation/Stock game from owned archive/Fallout New Vegas/FalloutNV.exe
1\workingDirectory=X:/Modding/Wabbajack preparation/Stock game from owned archive/Fallout New Vegas
2\binary=X:/Modding/Wabbajack preparation/Stock game from owned archive/Fallout New Vegas/FalloutNVLauncher.exe
2\workingDirectory=X:/Modding/Wabbajack preparation/Stock game from owned archive/Fallout New Vegas
3\workingDirectory=X:/Modding/Wabbajack preparation/Stock game from owned archive/Fallout New Vegas
</code></pre>
<p>Identify each entry by its title; numbers shown are from v0.1.1. NVSE's binary remains in the new modlist's Root - xNVSE 6.4.9 mod. Do not replace the entire INI, copy another installation's INI or change unrelated entries. Save and reopen the new MO2.</p>
<h2 id="check-the-profile">6. Check the profile</h2>
<ol>
<li>Open INSTALL\ModOrganizer.exe, <strong>not</strong> any existing MO2 installation.</li>
<li>Select <strong>TTW 3.4 - WSG Phase 2 Six Extra Mods Test</strong> in the profile selector (the preserved source profile name).</li>
<li>Check the four manually completed mods are enabled and populated, and YUPTTW 13.9.1 loads after the TTW base.</li>
<li>Confirm the expected values in MO2:</li>
</ol>
<table>
<thead>
<tr>
<th>Item</th>
<th style="text-align: right;">Expected</th>
</tr>
</thead>
<tbody>
<tr>
<td>Active mods</td>
<td style="text-align: right;">449</td>
</tr>
<tr>
<td>Active plugins</td>
<td style="text-align: right;">175</td>
</tr>
<tr>
<td>Separators</td>
<td style="text-align: right;">31</td>
</tr>
<tr>
<td>xNVSE</td>
<td style="text-align: right;">6.4.9</td>
</tr>
<tr>
<td>Resolution</td>
<td style="text-align: right;">3440 × 1440</td>
</tr>
</tbody>
</table>
<ol start="5">
<li>Leave the included Root Builder 5.1.1 configuration intact. Auto-build, backup and cleanup deploy the root files at launch and restore the clean game on exit. Do not manually apply another 4GB patch or copy xNVSE into the game root.</li>
<li>Do not sort with LOOT, move plugins, install the WSG guide again, regenerate LOD or add unrelated mods. Compatibility patches, runtime configuration and generated LOD are already included.</li>
</ol>
<h3 id="change-the-resolution-if-needed">Change the resolution if needed</h3>
<p>The profile ships with fullscreen 3440 × 1440. On another monitor, close MO2 and edit only the existing display settings within:</p>
<pre><code>INSTALL\profiles\TTW 3.4 - WSG Phase 2 Six Extra Mods Test\falloutprefs.ini
</code></pre>
<p>The tested values are:</p>
<pre><code class="language-ini">[Display]
bFull Screen=1
iSize W=3440
iSize H=1440
</code></pre>
<p>Change iSize W and iSize H to the monitor's native resolution if needed. Do not replace the entire INI. Keep the packaged ultrawide compatibility mods enabled; check the menus and HUD on a different display.</p>
<h2 id="first-launch">7. First launch</h2>
<ol>
<li>In the top-right MO2 executable menu, select <strong>Tale of Two Wastelands</strong>.</li>
<li>Press <strong>Run</strong>. Do not start from Steam or directly from FalloutNV.exe.</li>
<li>Allow first-launch initialisation and wait for the main menu.</li>
<li>For a new playthrough, select New Game. Personal saves are not bundled. Avoid importing an unrelated save from a differently modded installation.</li>
<li>Check gameplay, menus, HUD, Pip-Boy and maps. Save, quit normally, then start via MO2 again and load the save.</li>
<li>After exiting the game, wait for Root Builder to complete cleanup before closing MO2 or starting another instance.</li>
</ol>
<p>The independent test loaded a copied quicksave into the Capital Wasteland, with all 51 NVSE plugins loaded, and restored the clean executable on exit. See <a href="https://thebestoftimes.moddinglinked.com/finish.html">The Best of Times – Final Steps</a> for general launch instructions.</p>
<h2 id="troubleshooting-and-final-checklist">8. Troubleshooting and final checklist</h2>
<table>
<thead>
<tr>
<th>Issue</th>
<th>What to check</th>
</tr>
</thead>
<tbody>
<tr>
<td>Archive not found</td>
<td>Confirm the exact requested archive name/version, reuse Compiler downloads if available, and retry the same installation.</td>
</tr>
<tr>
<td>Wrong game executable</td>
<td>The manifest expects the stock Steam FNV 1.4.0.525 executable. Use a clean supported copy; do not patch the stock executable before installing.</td>
</tr>
<tr>
<td>Missing Fallout3.esm, TTW or other masters</td>
<td>Check that the generated TTW masters and BSAs are directly inside the enabled TTW placeholder, and that MO2 points at clean New Vegas.</td>
</tr>
<tr>
<td>Maps are missing</td>
<td>Check the compressed placeholder contains the Textures hierarchy and 12 payload files. Keep its existing priority after the main maps.</td>
</tr>
<tr>
<td>MAC-TEN files are missing</td>
<td>Confirm the MPI is beside the installer and owned clean Fallout 3 and DLC are available. The generated meshes folder belongs inside the MAC-TEN placeholder.</td>
</tr>
<tr>
<td>Game crashes at startup</td>
<td>Check all four manual components, the installed runtime prerequisites, the correct game path, and the Tale of Two Wastelands executable in MO2. Keep Root Builder enabled. Review MO2 and game-root logs, particularly nvse.log and CrashLogger.log.</td>
</tr>
<tr>
<td>MO2 refresh crashes</td>
<td>Close the game, allow Root Builder cleanup, then close and reopen MO2. An earlier refresh crashed after temporary external file edits during testing; a clean restart and repeated refresh succeeded.</td>
</tr>
<tr>
<td>Menus are clipped</td>
<td>Check the new profile's display settings and the included ultrawide compatibility mods.</td>
</tr>
<tr>
<td>Game root remains patched after exit</td>
<td>Wait for Root Builder to finish clearing. If cleanup failed, do not launch another session or verify the game over deployed files. Review Root Builder's log and clear/restore the deployment first.</td>
</tr>
</tbody>
</table>
<p><strong>Before playing:</strong></p>
<ul class="contains-task-list">
<li class="task-list-item"><input disabled="disabled" type="checkbox" /> Wabbajack completed successfully using the final v0.1.1 package.</li>
<li class="task-list-item"><input disabled="disabled" type="checkbox" /> The modlist is installed in its own directory.</li>
<li class="task-list-item"><input disabled="disabled" type="checkbox" /> TTW base, compressed maps, OGG Vorbis and MAC-TEN are present.</li>
<li class="task-list-item"><input disabled="disabled" type="checkbox" /> MO2 points to the clean New Vegas game.</li>
<li class="task-list-item"><input disabled="disabled" type="checkbox" /> 449 mods and 175 plugins are enabled in the original order.</li>
<li class="task-list-item"><input disabled="disabled" type="checkbox" /> Game launches, a save loads successfully, and Root Builder clears on exit.</li>
</ul>
<h3 id="backups-and-updates">Backups and updates</h3>
<p>Keep the final .wabbajack package, metadata, verified download bank and your private manual-source backups. Back up personal saves in the new MO2 profile before reinstalling or updating. The pack is pinned to its verified versions; do not independently update mods if you intend to keep the same tested build.</p>
<h3 id="build-verification">Build verification</h3>
<ul>
<li>Wabbajack 4.3.2.2, MO2 2.5.2, Root Builder 5.1.1.</li>
<li>423 source entries; 68,782 installation directives.</li>
<li>Clean independent install completed; installation verifier found <strong>zero errors</strong> before the manual inputs were added.</li>
<li>All 67,399 original mod payload files matched SHA-256 after including the MAC-TEN output. Gameplay smoke test passed.</li>
<li>The local test reused previously generated, verified owned TTW and MAC-TEN outputs. Their original conversion installers were not independently rerun. A fresh installation must complete those conversions. The local archive bank was used rather than downloading every archive again. A brief gameplay test cannot guarantee stability in every quest or worldspace.</li>
</ul>
<p>The final .wabbajack file is 726,300,300 bytes (approximately 693 MiB). Its SHA-256 is:</p>
<pre><code>78F6ED6A330EBB2D42DCB342466D0B2A4987036EC2362661472C23000A64F105
</code></pre>
<p>The stock FNV executable verified for this package had SHA-256:</p>
<pre><code>3A87F92F011E5DC9179DDF733CF08BE2B39EA6E5B7A8A9E3A9A72DAFCC1B104D
</code></pre>
<p>See the separate <a href="Wabbajack%20build%20and%20test%20report.md">build and test report</a>, <a href="Independent%20install%20verification.log">install verification log</a> and <a href="Independent%20gameplay%20smoke%20test.jpg">successful gameplay screenshot</a> in Compiler output.</p>
<h3 id="references-and-credits">References and credits</h3>
<ul>
<li><a href="https://wiki.wabbajack.org/user_documentation/Installing%20a%20Modlist.html">Wabbajack documentation</a></li>
<li><a href="https://thebestoftimes.moddinglinked.com/">The Best of Times</a></li>
<li><a href="https://mod.pub/ttw/133/files">Tale of Two Wastelands</a></li>
<li><a href="https://wastelandsurvival.guide/">Wasteland Survival Guide</a></li>
<li><a href="https://kezyma.github.io/#/rootbuilder">Root Builder</a></li>
<li><a href="https://www.nexusmods.com/newvegas/mods/90284">MAC-TEN FO3 TTW</a></li>
</ul>
<p>All credits belong to the respective game, guide, tool and mod authors. This guide is for the private TTW WSG Phase 2 pack. Do not redistribute the game data or private converted outputs.</p>
</main></body></html>
