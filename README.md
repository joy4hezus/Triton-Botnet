<div align="center">

```
████████╗██████╗ ██╗████████╗ ██████╗ ███╗   ██╗
╚══██╔══╝██╔══██╗██║╚══██╔══╝██╔═══██╗████╗  ██║
   ██║   ██████╔╝██║   ██║   ██║   ██║██╔██╗ ██║
   ██║   ██╔══██╗██║   ██║   ██║   ██║██║╚██╗██║
   ██║   ██║  ██║██║   ██║   ╚██████╔╝██║ ╚████║
   ╚═╝   ╚═╝  ╚═╝╚═╝   ╚═╝    ╚═════╝ ╚═╝  ╚═══ 
```

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=18&pause=1000&color=00D9FF&center=true&vCenter=true&width=700&lines=High-performance+networking+toolkit+in+Go;Built+for+engineers%2C+not+beginners.;If+you+know+%E2%80%94+you+know." alt="Typing SVG" />

![Go](https://img.shields.io/badge/Go-1.21+-00ADD8?style=flat-square&logo=go&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-00D9FF?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=flat-square)
![Author](https://img.shields.io/badge/Author-joy4hezus-blueviolet?style=flat-square)

</div>

---

## ◈ Overview

> **Triton Botnet** — Pure architect high-performance network toolkit on Go,  
> written for engineers who know what to do, the tour is easy to fork and adapt.

<!-- 
  ┌────────────────────────────────────────────────────┐
  │ Description      │
  └────────────────────────────────────────────────────┘
-->

Triton Botnet scans a wide range of vulnerable camera models such as: DVR, NVR, Dahua, HikVision, Xiongmai, UniView, TVT, D-Link, exploits through ready-made and known vulnerabilities, automatic brute-force for operational speed, integration into a botnet for full ram memory attacks from IoT.

Written in pure Go with minimal dependencies, no magic, just transparent and predictable logic..

---

## ◈ Features


```
  ◆  TCP,UDP,HTTP,HEX,RHEX,TCP,ICMP Method Attacks
  ◆  Layer 3: ICMP FLOOD, IP Fragmentation, Smurf Attack 
  ◆  Layer 4: TCP,UDP,SYN FLOOD
  ◆  Layer 7: HTTP(CPU,RAM,workers), SlowPost,R.U.D.Y. 
  ◆  DNS Water Torture, (Reflection/Amplification)
```

<!-- └────────────────────────────────────────────────────────┘ -->

---

## ◈ Requirements

```yaml
language : Go 1.21+
os       : Linux (recommended), macOS, Windows
arch     : amd64 / arm64
```

---

## ◈ Build

```
This project is not intended for beginners.

If you need a tutorial on how to build a Go project —
this is probably not the right tool for you.

Those who know, will figure it out.
```

---

## ◈ Configuration

<!-- ┌─ edit ─┐ -->

```go
// server/server.go, add ur ssh-key to the assets folder
func New() {
	Config := &ssh.ServerConfig{
		
		PasswordCallback: func(c ssh.ConnMetadata, pass []byte) (*ssh.Permissions, error) {

			Raw, error := database.User_Auth(c.User(), string(pass))
			if !Raw && error != nil {
				return nil, errors.New("database fault")
			} else if !Raw {
				return nil, errors.New("invaild details for "+c.User())
			} else if Raw {
				return nil, nil
			}

			return nil, errors.New("error")
		},

		ServerVersion: "SSH-2.0-OpenSSH_8.6p1 "+versions.GOOS_Edition.Version+" "+versions.GOOS_Edition.Edition,
	}
}
```

---

## ◈ Notes

- The project is delivered **as-is**, without warranty and technical support
- Issues and PR are welcome from those who understand what they are doing
- Do not ask questions that are answered in the source code

---

<div align="center">

```
┌──────────────────────────────────────────────────────┐
│                                                        │
│   "Simplicity is the soul of efficiency."             │
│                                      — Austin Freeman  │
│                                                        │
└──────────────────────────────────────────────────────┘
```

Made with precision by **[joy4hezus](https://github.com/joy4hezus)**

If u wish to support me BTC: bc1qcvt4q62lu4aqtd9jqm6ssf485vmprsnsn76n82

![visitors](https://komarev.com/ghpvc/?username=joy4hezus&color=00D9FF&style=flat-square&label=views)

</div>