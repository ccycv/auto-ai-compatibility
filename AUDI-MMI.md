# GPT Live on the original Audi A4 B9 MMI

**Field guide · 16 December 2026 · One development vehicle**

**[Watch the Audi MMI demo on TikTok](https://vm.tiktok.com/ZN8XKjLJA/)** · [@cristian_is_c](https://www.tiktok.com/@cristian_is_c)

[What worked](#what-worked) · [Architecture](#architecture) · [Try it](#parked-checks) · [Troubleshooting](#troubleshooting) · [File reference](AUDI-FILES.md)

Press the steering-wheel Voice button, ask for a square by name, then say “Navigate there.” On the test car, the assistant used the current town to find the square, displayed it on the Audi map and started the car’s own route guidance. We checked the active route separately by asking about remaining time and fuel use.

This guide explains what was demonstrated, how to check the results on an already adapted unit, and [which files serve each feature](AUDI-FILES.md). The public repository contains documentation only. It supplies no software, credentials, installation procedure or licence activation method.

## Before you start

> [!WARNING]
> **Proceed only if you understand and accept the risks. You are responsible for any changes you make and their consequences.** An incompatible file or interrupted update can disable the screen, audio, navigation or the entire MMI, erase settings and require professional recovery or replacement. The project is experimental, independent of Audi and provided without warranty.
>
> Before any modification, have a qualified specialist verify the exact unit, preserve the original files and configuration, check the backup and establish a recovery plan that works even with a blank screen. A backup alone does not guarantee recovery. If you cannot accept that risk, leave the vehicle unchanged.

Run the checks below while parked in **P**, with the vehicle stationary. Keep factory warnings, camera views and other priority functions available. Stop testing if a display goes blank, a native function fails to return or the car needs your attention. Never use the game while driving.

| Identify first | Test vehicle |
| --- | --- |
| Vehicle | Audi A4 B9 2.0 TFSI quattro, originally a US-market car, converted to European navigation |
| Main unit | Harman MHI2Q, software `MHI2Q_ER_AUG22_P5092`, MU 1329, QNX |
| Interfaces | Steering-wheel Voice button, original microphone and speakers, MMI dial and joystick, central screen and Virtual Cockpit |
| Data | The MMI application could reach online services over the vehicle’s cellular connection. No phone hotspot or computer was needed for everyday use. |
| Road database | The unit reported ECE 2027, version 0470 (P470), after a separate owner-performed map update. This is a map version, distinct from MU 1329. |

**Checking another car?** Read the software and navigation versions in the normal MMI version information screen. Record the full software string, region, installed displays and available data connection. Matching the badge, model year or LTE icon cannot establish compatibility. Even the same firmware may have different audio, data and control interfaces. Do not change firmware to match this example.

## What worked

| Capability | Evidence from this project | Boundary |
| --- | --- | --- |
| Voice and audio | A short Voice press opened a Romanian conversation on the car microphone and speakers. Music yielded to speech and returned after the session. The active indicator appeared on the central screen. | Long press kept its factory behavior, including the phone assistant when available. |
| Vehicle briefing | The assistant reported available readings, compared short- and long-term consumption, identified the drive select profile and read service distance. | The profile was read only. Estimated range is different from measured tank contents. |
| Vehicle context | The MMI reported zero speed, stationary state, gear P, a fuel warning and oil-level status during parked checks. | A reported oil-level status cannot establish oil temperature, quantity or overall engine health. |
| Radio and media | Read the FM station and list, tuned by frequency, identified Bluetooth and returned to phone audio. Bass and treble could be queried. | A scan returned 23 frequencies on one occasion. The list and station names vary with reception. |
| Location and web | Read GPS, searched nearby places and combined a location clue with online information to infer the likely venue. | A venue match is an inference. No camera image was used. |
| Navigation | Displayed a landmark without a city, followed “there,” checked guidance, reported route estimates, repeated an instruction and stopped guidance. Main-map zoom changed. | Zoom was observed on the central display. Independent cockpit zoom was not verified. |
| Satellite imagery | Real HERE photographs appeared beneath Audi roads on both displays. Standard mode restored the road map. | Imagery, road data and the saved display preference have separate lifecycles. |
| Cabin lighting | Read and adjusted the shared **Background light** control. Verified 40%, a 100% to 95% step and return to 100%. | One dial, in steps of five. Separate zones and RGB were not validated. |
| Home | Read light state through a NAS service. The owner observed the selected vehicle gate move after one voice request. | The relay acknowledges a pulse. A separate position sensor would be needed to confirm open or closed. |
| Parked game | Freedoom ran on the MMI with live graphics, sound, voice commands, full turns and joystick input. The Audi status strip stayed visible. | Requires the game data on SD1 and the parked conditions. |
| Startup and recovery | The voice client started automatically. A separate cellular maintenance connection recovered after a controlled interruption. | The assistant depends on MMI power and network access. No availability is promised once the car goes to sleep. |

## Architecture

The MMI runs the voice client, handles the physical controls and reads vehicle data. OpenAI processes the conversation online. The Cloudflare Worker serves map imagery. A home service on a network-attached storage device (NAS) handles lights and the gate. Neither the Worker nor the NAS carries the microphone stream.

```mermaid
flowchart TB
    driver["Driver · Voice button"]
    subgraph car["Audi MMI · QNX"]
        ui["Mic, speakers, indicator"]
        client["Assistant client"]
        data["Sensors and GPS"]
        controls["Radio, lights, nav"]
        game["Game · SD1"]
        maps["Both Audi maps"]
        ui <--> client
        data --> client
        client <--> controls
        client <--> game
        controls --> maps
    end
    driver <--> ui
    client <-->|Cellular data| ai["OpenAI voice + tools"]
    client <-->|Address| geo["Geocoding"]
    ai <--> web["Web search"]
    ai <-->|Home tools| nas["Home NAS"]
    nas <--> devices["Lights and relay"]
    maps <-->|Imagery| cache["Worker cache"]
    cache <-->|Cache miss| here["HERE imagery"]
    classDef local fill:#e6f4f1,stroke:#167668,color:#103a35
    classDef online fill:#eaf1ff,stroke:#365f9e,color:#16375c
    classDef home fill:#fff1df,stroke:#b3610e,color:#582a05
    class ui,client,data,controls,game,maps local
    class ai,web,geo,cache,here online
    class nas,devices home
    style car fill:#f4faf9,stroke:#679c96,color:#143b37
```

**What leaves the car?** Voice processing uses an online service. A requested reading can become part of the conversation. Address lookup may send coordinates to a geocoder. Nearby searches can disclose a place or area. Imagery requests identify the map area being viewed. Home tools can include device names and states. Review data sharing, provider terms, coverage and usage costs before enabling these services. Keep recordings, locations, account identifiers, keys, VIN and unredacted logs out of public issues.

## Parked checks

Use these checks on an **already configured** system. The examples below pair an English translation with Romanian wording for the tested voice profile. English recognition has not been validated. Some checks require an active native route, a particular audio source or an optional home service.

### 1. Start with a question you can verify

Select FM at a low volume. Note the station and the distance to the next oil service in the car’s own menus. Press Voice briefly and wait for the greeting.

| English meaning | Romanian example | Check |
| --- | --- | --- |
| Which station is on and how far until the oil change? | “Ce post ascult și câți kilometri mai am până la schimbul de ulei?” | Compare both values. One test returned KISS FM at 99.0 MHz and 8,100 km. Use your own readings for comparison. |
| How are we doing for the trip? | “Cum stăm pentru drum?” | Expect a short summary of available readings. Missing sensor values should be omitted. |
| How does recent consumption compare with the long-term average? | “Cum e consumul pe termen scurt față de cel lung?” | Compare the two trip memories using the same units. |
| Which drive select profile is active? | “Ce profil drive select am?” | Compare with the selected profile in the Audi menu. |

End the session with a short Voice press or let it go quiet after the reply. In a parked test the radio had returned after 40 seconds of silence. The client defers its normal idle timeout during tracked work and response playback. Network loss, loss of audio focus and manual cancellation can still end a session.

### 2. Try a location clue and a route

1. **“Can you guess where I am? It has something to do with water.”** Try “Ghicește unde sunt. Are legătură cu apa.” Ask what nearby result supports the guess. In the car-wash example, GPS narrowed the area and a web search supplied possible venues. Several businesses can share one site.
2. **“Show me Union Square on the map.”** Try “Arată-mi Piața Unirii pe hartă.” This worked in Timișoara. Elsewhere, substitute a known local landmark. If GPS cannot establish the town or several matches remain, give the town and street. Check the pin before continuing.
3. **“Navigate there.”** Say “Navighează acolo” in the same conversation. Check the destination on the native Audi map. A pin alone does not mean guidance has started.
4. **“Is guidance active? How long and how many litres to get there?”** Try “Mai e activă ghidarea? Cât durează și câți litri estimezi până acolo?” Compare the answer with the Audi route. The fuel figure uses long-term average consumption and distance to the next stop. Actual fuel use can vary.
5. **“What is the next street?”**, **“Repeat the instruction”**, **“Stop guidance.”** Try “Care e următoarea stradă?”, “Repetă indicația” and “Oprește ghidarea”. Wait for each result. Verify that guidance ends.

### 3. Check radio and interior lighting

| English meaning | Romanian example | Expected behavior |
| --- | --- | --- |
| How many FM frequencies can you see? | “Câte frecvențe FM vezi?” | Counts distinct frequencies from the current tuner list, including unnamed entries. Favourites can differ. |
| Tune to Radio ZU at 95 FM. | “Pune Radio ZU pe 95 FM.” | Use a known local frequency. Check the display and listen. An RDS name may arrive only after tuning. |
| What is the audio source? | “De unde vine muzica?” | With Bluetooth playing, check that it identifies Bluetooth and playback returns after Voice closes. |
| Set the car’s ambient light to 40%. | “Pune lumina ambientală din mașină la 40 la sută.” | Watch **Vehicle settings → Background light**. Ask “La cât este acum?” and compare with the dial. |
| Increase it by one step. | “Mărește lumina ambientală din mașină cu o treaptă.” | On the tested scale, 40 becomes 45. Restore your original setting when finished. |

### 4. Compare the two map displays

Open the native map in the Virtual Cockpit and on the central screen. In **Map settings → Map display**, select **Satellite** and return to the map. Give the first view time to load. Look for actual photographs behind the road labels on each screen. Select **Standard** to compare. Try “Mărește harta cu un pas” (“Zoom in one step”) while watching the central screen.

The project used separately sourced HERE imagery. A real-image test from a computer took 669 ms for the first image, then 251 ms and 225 ms for two repeats with zero additional HERE requests. These are individual Worker response times. Loading a whole map over the car’s cellular connection takes additional time. A local MMI cache was observed. Its reuse across restarts and the restored Satellite preference still need separate confirmation.

### 5. Check the optional home connection

Start with a harmless read such as “Verifică dacă lumina din living este aprinsă” (“Is the living-room light on?”). Use a name from your own inventory. Resolve ambiguous names before requesting a change. For an authorized light, ask for an explicit on or off state and compare the reported state with the actual lamp.

The home integration also supports multiple named lights, existing groups and scenes, service health and recent activity. These depend on the household configuration. Check each affected light separately if the service reports partial success. The cabin tests did not exercise every household action.

**Treat the gate as a separate physical action.** The selected relay accepts a single pulse for either “open” or “close.” The controller decides what that pulse does. Only request movement when you can see the gate and the area is clear. If the reply is unclear, check the actual gate before doing anything else. Do not repeat the command to obtain confirmation.

### 6. Run the optional parked game

With the vehicle in P, the data card in SD1 and the main Audi carousel visible, press Voice briefly. Say “Am nevoie de acțiune” (“I need some action”) or “Pornește jocul” (“Start the game”). Wait for the level to appear.

| Control | Result |
| --- | --- |
| Turn the MMI dial | Turn continuously in either direction, including a full rotation. |
| Tilt the joystick forward or back | Move forward or backward. A sideways tilt turns. A center press still belongs to the Audi menu. |
| “Înainte”, “Stânga”, “Dreapta”, “Stai” | Move forward, turn left, turn right or stop moving. |
| “Trage” / “Foc” | Request one in-game action. “Trage” was confirmed in the cabin. |
| “Închide jocul” / “Ieși din joc” / “Gata” | Exit the game. A short Voice press also cancels the voice session. |

The full 640 × 400 game frame, including its own status panel, fits above the Audi status bar. The game stays active until exit or loss of eligibility. Losing the parked state, fresh vehicle data, foreground view or voice session ends play. After exit we observed zero running game processes. The voice service remains available.

## Troubleshooting

| Symptom | What to check first |
| --- | --- |
| Voice opens a phone assistant | Use a brief press from the native Audi menu. Holding Voice can invoke the phone even when Android Auto is in the background. |
| A station appears in the car but has no name in the answer | Ask for the frequency list. Confirm the MHz value locally. Missing RDS text does not establish that the station is absent. |
| The assistant cannot find a landmark | Supply the city and a nearby street. Verify the pin before requesting a route. GPS alone cannot identify a building entrance or a free parking space. |
| The map is visible but no guidance is reported | Wait for route calculation and ask again for the active route. Check the destination and route banner before sending another command. |
| Satellite is selected but roads appear alone | Check imagery availability, connectivity and provider quota independently of the road database. A road map update does not supply imagery. |
| A home device stops responding | Check its local app, service and network. Automatic address discovery cannot bring a device back from a different network. Verify physical state before retrying. |
| Voice returns to music during a task | Check coverage and whether another source took audio focus. A disconnected conversation cannot cancel an action already delivered. |

## Limits of this build

The front HVAC power state and automatic recirculation preference were readable in a local probe. Window comfort settings were also visible. These settings cannot establish cabin temperature, compressor operation, seat heat or actual window position. No working control of those functions, exterior lights, vehicle motion or driver-assistance systems is claimed. The windshield assistance camera did not supply a verified image. Oil and coolant temperatures, precise tank volume and individual electrical loads were not reliable enough to include in a briefing.

For a new unit, record **software version, equipment, source, requested result, observed result and restoration** for each check. Mark anything you could not verify as unknown. Share only redacted results.

[File reference and validation notes](AUDI-FILES.md) · [Compatibility overview in Romanian](README.md)
