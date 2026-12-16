# Audi A4 B9 · Files by feature

[Project guide and risk notice](AUDI-MMI.md#before-you-start) · [Architecture diagram](AUDI-MMI.md#architecture) · [Parked checks](AUDI-MMI.md#parked-checks)

**Scope · 16 December 2026.** This inventory describes the files added or adapted for one MHI2Q P5092 / MU 1329 project. It distinguishes installed components, development files and data observed during testing. The same application package serves several features. Seeing a source name here does not mean a separate file was installed in the car.

> [!WARNING]
> **Use this information at your own risk.** A wrong component can leave the unit unusable. Proceed only if you accept the possibility of damage, data loss and professional repair costs. Confirm the exact equipment, a verified backup and a viable recovery plan first. No warranty or compatibility guarantee is provided.

## Installed components and data

Names below identify the component and its role. This is a reference for comparing implementations. No file contents, patch locations, private network settings or installation steps are published.

| Area | File | Purpose and scope |
| --- | --- | --- |
| MMI startup | `startup.sh` | Existing startup file adapted for automatic availability of the assistant after normal boot. |
| MMI application | `start.sh`, `client.jar` | Project service and client for voice, data collection, local actions and the optional game. The service can remain available between conversations. |
| MMI application support | `make-pipe.elf`, `ca.pem` | Packaged support for audio transport and trust verification. These are dependencies, not separate voice features. |
| Audi user interface | `mmivoice-short.jar` | Project extension for short Voice activation, audio access, the session indicator, native map requests and the optional game surface. |
| Satellite display | `owned-satellite-menu.jar` | Project extension for map display selection on the main screen and Virtual Cockpit. |
| Navigation graphics | `libPresentationController.so`, `libHereSatImageDownloaderATF.so` | Native libraries adapted for the project’s imagery presentation and delivery. These names are specific to the tested software. |
| Navigation diagnostics | `servicemgr_usercommands.json` | Supervisor configuration used during navigation lifecycle tests. It is not a map update or a normal voice command. |
| Optional maintenance | `admin.sh` | Separate owner maintenance connection over cellular data. Ordinary voice and map requests have their own channels. |
| Parked game | `phase1-feed` | On-demand native game executable. It exits when play ends. |
| Game card | `freedoom1.wad` | Freedoom data read from SD1. This is a required game asset, separate from the installed executable. |
| Native map cache | `satimages.db` | Existing imagery cache observed on the unit. It is managed by navigation and is listed only to distinguish cached images from road data. |
| Road network | NavDB, ECE 2027 / 0470 | Owner-updated database package. The project verified the version separately from satellite imagery. No database or licence files are distributed here. |

The Voice integration used a separate extension. The original `lsd.jxe` and `lsd.sh` were reference files for that work. Do not mistake them for files replaced by the Voice project.

## Development file index

The directory names below refer to the development projects. They are **not download links**. The first table uses the native client source tree. The others use paths relative to the integration project, with a directory prefix shown above each table. This public repository contains neither source tree.

### Voice and audio

| Feature | Native client files | Purpose |
| --- | --- | --- |
| Steering-wheel Voice | `hmi/VoiceTap.java`, `hmi/BuildCandidate.java`, `hmi/BuildAudioCandidate.java` | Short-press entry and cancellation, while keeping the factory long-press behavior. |
| Cabin audio | `hmi/VoiceAudio.java`, `stream/VoiceStream.java` | Use the original voice audio path and return control to the previous source. |
| Active indicator | `hmi/SessionIndicator.java` | Show the session indicator while the app owns the voice session and remove it when that session ends. |
| Conversation | `direct/DirectLive.java`, `direct/LiveSocket.java`, `direct/HomeConfig.java` | Direct online conversation from MMI, speech transport and the generated assistant profile. |
| Reliability | `direct/TimeAnchor.java`, `direct/SessionMetrics.java`, `direct/RotatingLog.java` | Connection time checks and bounded operational diagnostics. |
| Automatic availability | `direct/start-persistent.sh`, `direct/install-persistent.py` | Project service lifecycle and release preparation. |

### Assistant, readings and cabin controls

Directory prefix **`integrations/audi_live/`**.

| Feature | Files | Purpose |
| --- | --- | --- |
| Personality, web and home | `session.py`, `capabilities.json` | Romanian greeting and responses, search, enabled home functions and capability descriptions. |
| Session continuity | `telemetry/LiveWork.java`, `telemetry/LocalToolWorker.java` | Keep track of pending work and preserve the conversation while a reply is being prepared. |
| Vehicle data | `telemetry/VehicleCollector.java`, `telemetry/VehicleCatalog.java`, `telemetry/VehicleReadings.java` | Gather available vehicle readings and distinguish usable values from stale or unverified ones. |
| Vehicle context | `telemetry/VehicleContext.java`, `telemetry/VehicleFunctions.java` | Supply motion context and the requested readings for spoken answers. |
| Trip and service | `driving/TripMetrics.java`, `driving/config.py` | Briefings, range, trip comparison, oil-service distance, active route and estimated consumption. |
| Radio, sound and map | `driving/DriveControl.java`, `driving/DrivingFunctions.java` | Current source, station labels, frequency selection, tone readings and native map commands. |
| On-demand local work | `driving/DrivingWorker.java`, `driving/DrivingPilot.java` | Local service requests and release of idle resources. The worker and the spoken conversation have independent lifetimes. |
| Cabin comfort | `driving/ComfortReadings.java`, `driving/BackgroundLight.java` | Shared light setting, supported adjustments and readback. Separate limited HVAC and window preferences from measured conditions. |
| Cellular maintenance | `lte_admin/admin.sh` | Maintain an independent support channel for the owner. It does not carry the normal GPT conversation. |

### GPS, navigation and satellite photography

Directory prefix **`integrations/audi_live/`**.

| Feature | Files | Purpose |
| --- | --- | --- |
| Location | `telemetry/VehicleLocation.java`, `telemetry/ReverseGeocoder.java`, `telemetry/GeocodeHttp.java` | Current GPS fix and approximate street or locality lookup using OpenStreetMap data. |
| Places and follow-ups | `navigation/NavigationTools.java`, `navigation/config.py` | Resolve landmarks, current town and the destination referred to by “there.” |
| Native map and route | `navigation/NavigationEndpoint.java`, `navigation/NavigationHmi.java`, `navigation/NavigationMailbox.java` | Separate showing a place from starting guidance while keeping the voice conversation responsive. |
| Both displays | `satellite_probe/hmi/OwnedSatelliteMenu.java`, `satellite_probe/hmi/BuildOwnedSelection.java` | Standard and Satellite selection for the main and cockpit maps. |
| Saved preference | `satellite_probe/hmi/BuildOwnedPersistence.java` | Address a reported reset to Standard. A cold-start result is still outstanding. |
| Imagery service | `satellite_probe/imagery_worker/worker.mjs`, `satellite_probe/imagery_worker/here.mjs`, `satellite_probe/imagery_worker/projection.mjs` | Request HERE photographs and prepare the geographic image format used by the Audi renderer. |
| Hosted cache | `satellite_probe/imagery_worker/cache.mjs`, `satellite_probe/imagery_worker/wrangler.continuous.toml` | Reuse previously fetched and prepared images on the Worker and retain usage accounting. |
| Map-update checks | `map_update/MapUpdateProbe.java`, `map_update/MapSelectionProbe.java`, `map_update/MapActivationProbe.java` | Read-only diagnostic tools for package recognition, available selections and reported status. They do not update maps or grant licences. |

### Home service and recovery

Paths are relative to the home service project root. This deployment used **Home Studio on a QNAP NAS**, with Livolo and SONOFF devices. The examples describe that service and should not be assumed to work with an arbitrary Home Assistant installation.

| Feature | Files | Purpose |
| --- | --- | --- |
| Lights, groups and scenes | `livolo_service/core.py`, `livolo_service/tools.py` | Device inventory, supported actions, target availability and per-device results. |
| Gate and address changes | `livolo_service/sonoff.py`, `livolo_service/mdns_helper.py`, `scripts/sonoff_mdns_read.py` | Recognize the configured relay after a local address change and check readiness before a single pulse. The service cannot observe gate position. |
| Service availability | `deploy/compose.qnap.yaml`, `deploy/compose.tunnel.qnap.yaml`, `deploy/qnap_reconcile.py` | Restore the service and its outbound connection after interruptions. Container recovery was tested independently. |

### Freedoom on the parked MMI

Directory prefix **`integrations/audi_freedoom/`**.

| Feature | Files | Purpose |
| --- | --- | --- |
| Native game and parked state | `experiment.c`, `feed.c`, `controls.h`, `parked.c`, `parking.h` | Run the game on demand, provide live frames, handle bounded input and stop when parked eligibility is lost. |
| Speech and effects | `voice/GameVoice.java`, `voice/GameWords.java`, `voice/GameAudio.java`, `voice/prepare.py` | Recognize game requests, cancel the current session’s game and play effects through the existing audio path. |
| Live image | `FrameReader.java`, `voice/GameLink.java`, `voice/GamePanel.java`, `voice/GameEal.java` | Display complete frames above the Audi status bar and release display resources. |
| Controls and lifecycle | `voice/indicator/GameDirections.java`, `voice/indicator/MenuDial.java`, `voice/indicator/IndicatorSlot.java`, `voice/indicator/IndicatorView.java` | Read joystick direction and continuous dial rotation during foreground play, maintain a fallback and return to the menu. |

## Validation notes

- **In the car.** The owner confirmed turning, joystick movement and spoken exit. The same run recorded 90 dial steps, 12 joystick events and 779 frames. After exit the game process was gone. These observations do not measure total Java memory consumption.
- **Subsequent refinements.** A separate stop request can end play even if the last word of the transcript arrives late. The client was checked after deployment. Releasing the panel while Voice remains open passed desktop tests and the update was installed for the next full MMI startup. Its memory effect has not been measured in the car.
- **On the server.** Repeated requests for the same satellite image were served without extra provider requests during a hosted test. No guarantee of offline imagery or free service follows from that result.
- **Outside the confirmed set.** Local media transport, voice control of satellite mode, map orientation and speaker volume have implementation or test work but lack the same in-car confirmation as FM tuning. Treat these separately from the verified actions.

[Return to the English field guide](AUDI-MMI.md)
