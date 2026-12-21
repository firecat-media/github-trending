Your Echo, rebuilt. Linux inside, Home Assistant in charge, no Amazon cloud. 

   What's new  ·
   Built on EchoLocal  ·
   Why  ·
   Screenshots  ·
   Stock vs TECHO5  ·
   Install  ·
   Under the hood  ·
   Community  ·
   Credits  ·
   TECHO5 ATHENA  ·
   TECHO5 Dot  ·
   TECHO5 Spot  ·
   TECHO5 Panel 

---

> **New in v1.6.80: "Alexa (Amazon's engine)" on the Echo Shows, and your own wake word replaced in place.**
> A Show can use Amazon's own wake engine from its own Fire OS backup or Amazon's update file for the model,
> Tessera tiles speak the screen's language, and the setup page gives three minutes to let yourself in.
> [What's new](#whats-new).

**TECHO5** (Tech Echo 5) is open firmware that turns smart displays and speakers into fast, private Home
Assistant devices, voice satellites where they have microphones: **Amazon's Echo Show 5 and Show 8**
(both generations of each), the **Echo Spot**, the **Echo Dot** 2nd, 3rd, 4th and 5th gen, the **Echo
2nd gen** and the **Echo Input**, Lenovo's **ThinkSmart View** desk display and the **Skylight Calendar
15** wall calendar. It replaces Fire OS and Alexa (or the device's own Android) with a small Alpine
Linux image and one Go daemon: a touch screen of its own on the Shows, the Spot, the ThinkSmart View and
the Skylight, and its light ring on the Dots. It started on the Show 5, which is where the name comes
from.

**No unlock needed: [TECHO5 Panel](https://github.com/HuskerMinion/techo5-panel)** is an Android app
with the same daemon inside, for the **Meta Portal** and **Android tablets** (Android 7.1 or later: a
Fire HD, a Galaxy Tab, a wall panel). It becomes the same Home Assistant voice satellite and screen,
and keeps itself up to date from its releases. Install the APK and add it in Home Assistant:
[docs/panel.md](docs/panel.md).

**Almost every Echo with a public unlock runs it.** [amonet](https://github.com/R0rt1z2/amonet) and
kamakiri open the 2016–2021 MediaTek Echos, saiyaku-athena opens the Show 8 2nd gen, and
[firebreak](https://github.com/Gamer92000/firebreak) opens the 2022 Echo Dot 5th gen and, through its
Echo 4th gen route adapted, the 2020 Echo Dot 4th gen. The Echo 4th gen itself (`laser`) has an unlock
but no port yet. All of them run the same daemon:

| Device | Model | Repository | Status |
|---|---|---|---|
|   **Echo Show 5, 2nd gen** (2021, `cronos`) | C76N8S | this one | In daily use |
|   **Echo Show 5, 1st gen** (2019, `checkers`) | H23K37 | this one, same binary; hardware notes in [techo5-checkers](https://github.com/HuskerMinion/techo5-checkers) | In daily use |
|   **Echo Show 8, 1st gen** (2019, `crown`) | C7H6N3 | this one, same binary | In daily use |
|   **Echo Show 8, 2nd gen** (2021, `athena`) | A8H3N2 | this one, same daemon on its own 64-bit mainline kernel; the story in [TECHO5 ATHENA](https://github.com/HuskerMinion/techo5-athena) | In daily use on two units |
|   **Echo Spot, 1st gen** (2017, `rook`) | VN94DQ | [TECHO5 Spot](https://github.com/HuskerM
