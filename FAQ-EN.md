# It's lagging, I have a weak PC/laptop
Most of the rendering (GPU) is taken away:

1. Mo' Bends

2. 3dSkinLayers

Just disable them or remove them from the modpack

# Server Installation
Is the game lagging? Or do you have a weak CPU? - offload the server part of the modpack to the server!

<details>
 <summary>

### Free hosting (https://play.hosting), or any other

 </summary>
</details>

<details>
 <summary>

### If you have a second PC

</summary>

1. Download the build with the **"serv"** suffix from the [Releases](https://github.com/THEY-modpack/THEY/releases), or Beta version using PowerShell:
```

```
  1.1. *For the **Release** version, extract the archive and run the ?INSTALLER?*

2. Download [Cleanroom](https://github.com/CleanroomMC/Cleanroom/releases) (which `installer.jar`)
3. Run **Cleanroom Installer** → **Install Server** → select your server folder → **OK**
4. Download **Radmin VPN**: https://www.radmin-vpn.com → Create Network → Invite your friends
5. Replace four values in `start.ps1`:

 * `$Java = "..."` — path to your `java.exe`

* `-Xmx` — maximum heap size

* `-Xms` — initial heap size

> ⚠️ Keep `-Xms` and `-Xmx` set to the same value

* `cleanroom-[version]-alpha.jar` — the name of the Cleanroom server JAR

---

<details>
 <summary>More information about the JVM arguments</summary>
  <sub>

 

* `-XX:+UseZGC` — Enables the Z Garbage Collector. Recommended for servers with 4 GB or more of allocated memory

 

* `-XX:+UseCompactObjectHeaders` — Reduces object header size (In a future release it is expected to be enabled by default)

 

* `-XX:+PerfDisableSharedMem` — Disables the legacy JVM `hsperfdata` interface, used by older diagnostic tools (VisualVM/jstat). Use JFR or Flare instead

 

* `--enable-native-access=ALL-UNNAMED` `--add-opens=java.base/java.lang=ALL-UNNAMED` `--add-opens=java.base/sun.nio.ch=ALL-UNNAMED` - Required for compatibility with Java 25–26.

 

* `-Dlog4j.configurationFile=config/log4j2.xml` — Uses a custom Log4j2 configuration (colored and formatted console output, from config/log4j2.xml)

 

* `nogui` — Disables the graphical server console (if the server supports a GUI)

 

* `Pause` — "Press Enter to continue..." after the server stops

   </sub>
</details>

---

6. Run `start.ps1`

> To stop the server, type `stop` in the server console

</details>