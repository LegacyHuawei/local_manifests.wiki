```

===================================
Since Fri Jun 12 16:26:00 EEST 2015
===================================

project local_manifests/
dd65d52 Revert "Add patch for KitKat LMK values"
78b9597 Add patch to optimize first boot speed

project android/
aa47169 cm: Use fork of aarch64 gcc for darwin as well
5515fd9 cm: Use fork of aarch64 gcc
5fe9731 5.1.1_r3 -> 5.1.1_r6
6901e79 manifest: remove final > extra
55977e2 Add cmsdk prebuilts repo.
fd19a7d Add Android Support Library prebuilts

project art/
1782e2d Improve dalvik cache pruning
913010c Revert "Revert "AArch64: Fix incorrect use of preceding LIR.""

project bootable/recovery/
0401aaa updater: Add LZMA support to blockimg
8110781 improve Rainbow Mode
a0d5ef2 RAINBOW MODE MOTHERFUCKERS
8bf5e55 recovery: bu: Support verity, incremental OTAs, and encrypted data
ce34fee recovery: bu: disable xcomp during backup/restore
2387b7c sr: Fix log text color

project build/
f50e3fb otatools: Only build f2fs tools on Linux
f32f688 otatools: Add f2fs tools to otatools builds
68d62a7 build: Allow packaging of factory image files into target files
8356ec9 misc_info: Add factory script location to misc_info when available
1db3c6e Allow setting the recovery density separately from the aapt config
1e8eaf9 arm64: Enable Cortex A53 Errata 843419, 835769 ldflags
808531f AArch64: Addressing Cortex-A53 erratum 835769
8ab3618 Revert "Disable -mcpu=cortex-a15 flag for krait"
0f1ef4b tools:releasetools:Use timestamp from build.prop while building system.img
cd8cb89 build: Fix device detection for a few of the envsetup commands
c13c1b2 build: Fix image creation for F2FS-only configuration
e78b239 releasetools: Add support for LZMA in blockimgdiff
bf3538c Merge tag 'android-5.1.1_r6' into cm-12.1
435b17f Revert "build: use common factory script and input more parameters"
2e33977 "LMY48G"
37da509 "LMY48F"
e399b9d "LMY48E"
4dc6a6a "LMY48D"
e60ffef "LMY48C"
c1f68ae definitions.mk: look for definitions.mk in device/*/build also
f9202f2 build: use common factory script and input more parameters
b8c066d Really include drawables for all densities.
2283792 minnow_max: search for cm.mk in additional directories
d944132 envsetup: repolastsync
ff3412c otasigcheck: Extract the key

project device/huawei/msm7x30-common/
7188605 msm7x30-common: Enable adaptive LMK
53b0054 init: Set FIOPS IO scheduler after boot
62af583 msm7x30-common: Don't need to copy FFMPEG config anymore
3d0f567 msm7x30-common: Set readahead value 512kb as default
b9b02d7 msm7x30-common: Add script to automatically update recovery image
f2adaa3 msm7x30-common: Remove custom recovery install script

project device/qcom/sepolicy/
be230d5 sepolicy: allow mm-pp-daemon to have access to sysfs_graphics
c34169e sepolicy: allow mm-pp-daemon to use binders in user variant
b6d89a9 sepolicy: Add SELinux policy rule for pp daemon socket calls
3555423 sepolicy: Add sepolicy rules for display clients
116aacb sepolicy: Add context label for '/persist/display/*'
fa2e85d Seandroid: Add policy for dts configurator and notifier nodes
238dd07 sepolicy: add permissions to set system property
881eea7 sepolicy: add rule to support tcm write on dpmwrapper socket
42fc5b9 sepolicy: allow dpmd to create self socket and netlink socket.
af2c6fd sepolicy: allow dpmd to connect to system_server
6fdf10d sepolicy: Allow iptable rule addition when WQE is enabled
6599f2c cnd: Allow nims to be removed
324ba9f Sepolicy: add rule to support ATP feature
6a2a0b7 sepolicy: Allow time_daemon to use POSIX clocks
802f07f Label factory reset protection partition.
f95decc selinux: Peripheral manager: Allow system server to talk to per_mgr
310f839 sepolicy: Update policy for peripheral manager
ca54507 sepolicy: Update sepolicy for qseecom rpmb component
92f86ac sepolicy: Add support for pm-proxy executable
622a951 sepolicy: Allow write to S3D node
0f5394a SEAndroid: Add access to res_info sysfs node
04946f0 Seandroid: Add policy for energy-awareness.
bf4e775 common: Fixup healthd's ability to deal with poweroff alarms
5746509 WFD: Revert SELinux changes for wfd running in its own service/domain

project external/android-visualizer/
38d5cf3 VisualizerView: add ability to disable drawing
fc9b944 Revert "visualizer: don't draw fade out paint when there's no content"
3a5b85a visualizer: don't draw fade out paint when there's no content
291c020 visualizer view: optimize allocations during drawing

project external/android/support-prebuilt/
3f3f929 Initial commit
5f28d74 Initial empty repository

project external/bluetooth/bluedroid/
3ccce52 Bluetooth losing HF connection to car-kit after 5 seconds
414322d Fix compile error in btif_rfcomm due to invalid comparison
a7d6435 bluedroid: Fix uninitialized variable warning

project external/chromium_org/
f02dfc7 net: disable SSLv3.

project external/dhcpcd/
60ea6f5 dhcpcd: Send unique IAID

project external/ffmpeg/
3b79b80 ffmpeg: Set cpu arch for silvermont config
74773c1 ffmpeg: Readd missing X86 fixups
796cb40 ffmpeg: Regenerate configurations for FFMPEG 2.7
2335923 ffmpeg: Add script to regenerate the configs
d7a1c6c ffmpeg: Update Android build configuration
6949e0a x86: Use yasm from prebuilts and don't depend on host install
81ab6be Add configuration for silvermont CPU based on Atom.
e5b00a5 Clean up some build-time warnings
8e4b83f Get ffmpeg building for emulatorx86
90392b9 ffmpeg: Fix variable collisions
f52b9bf build: Use ARM mode for arm32 builds
67d3d8b Fixup armv8-a building, and make multiarch builds work
f6ac7cc avutil: Use _SC_NPROCESSORS_CONF
43b5192 Update Android build for FFMPEG 2.5
f605d2a Android porting for ffmpeg 2.1 release

project external/flac/
78683d1 Merge tag 'android-5.1.1_r5' into cm-12.1

project external/icu/
0a41d95 Revert "icu: add Kiev summer time zone translation"
36dc0a7 icu: add Kiev summer time zone translation

project external/jpeg/
2b62e44 Enable neon optimization for 32bits.

project external/libnfc-nci/
4b08a00 Merge branch 'cm-12.1-nxp' into HEAD
48ea540 pn547: Don't attempt to downgrade firmware
09f86f3 pn547: Force rewrite of config even if we think it's the same
18862aa libnfc-nci: Add NXP chip type disambiguation
8e4a826 Rename NXP HAL
47b6816 Include stl symbols and headers
9cfc94e Update .conf file
9ae659e Add Peer-To-Peer priority mechanism
6de0db5 Adding MiFARE DESFire format support
6114606 Correct corrupted CC value on MIFARE ULC tag
5629b15 T1T HR0 and HR1 parameters missing in tag dectection
fc700c3 Increase maximum AID routing buffer length and entry size.
a18233a Increase APDU buffer size to support extended APDU
102fc9b Fix unhandled NCI errors and wrong states
e8720be Increase HCI EVT buffer size
4c66914 Fix maximum HCP package size
fd41b76 Memory leak and NULL pointer check fixes
c631944 Code inspection fixes
955c4b1 Changes base on coding conventions rules
382b6a7 Fix board-specific HAL module naming
8c3a43e nfc_nci: Allow passing in the HAL suffix as a variable
37d62d7 Merge "Add NFC-DEP routing"
ca49e1a Add NFC-DEP routing

project external/libpng/
3ffd050 Merge tag 'android-5.1.1_r5' into cm-12.1

project external/libtar/
6f1e8f6 libtar: Support transparent compression

project external/libvpx/
bd6949a Merge tag 'android-5.1.1_r5' into cm-12.1

project external/openssl/
2241801 openssl: host: Only show warning if HOST OS is not linux or darwin

project external/sepolicy/
126d57e sepolicy: Remove profiles from context, moved to cm
887d7af Define types for userdata and cache block devices.
f207533 Revert "WFD : Adding policy exceptions in app domain for wfd"
1d7bc1d domain: Restore original neverallow rules for shipping builds

project external/stagefright-plugins/
b384c5f stagefright-plugins: Restructure the code
68d9c45 stagefright-plugins: Remove Vorbis/MP3/H263/H264/HEVC
ce6fc45 stagefright-plugins: Fix adaptive buffer and crop handling
a82d5bd stagefright-plugins: Add special handling of DivX files
529ea8c stagefright-plugins: Improve seeking further
e9eddbf stagefright-plugins: Disable lowres
3272744 stagefright-plugins: Update codec list with capabilities
36780e8 stagefright-plugins: Set sensible defaults for audio decoders
e5f8759 ffmpeg: Remove a couple of codecs we don't need
ee5d283 stagefright-plugins: Minor fix for FFMPEG 2.7
1e35faa stagefright-plugins: Convert tabs to spaces
f50a061 stagefright-plugins: Refactoring the extractor
1778caf stagefright-plugins: Clean up makefiles
56bdc69 stagefright-plugins: Move and update codec XML
86506b6 stagefright-plugins: Refactor the decoders

project external/whispersystems/WhisperPush/
efbad8a Automatic translation import
8226960 WhisperPush: Update Terms Of Service and Privacy URL
69f768b Automatic translation import
f22222a WhisperPush: accept registration SMS from any number
d4bae94 Automatic translation import
9edd25a WhisperPush: add weekly active users metric
ba78f1e WhisperPush: service for WPv2 update to interrogate/disable v1
125c51a WhisperPush: add Twilio SMS number for Indonesia
34eeeb6 Automatic translation import
5d1d882 Do not launchGcmRegistration if never registered
6fdfa64 Automatic translation import

project external/whispersystems/curve25519/
fab8a9d Merge "curve25519: prevent dex2oat method verify failure" into cm-12.1

project external/wpa_supplicant_8/
48e2a66 eap_peer: Make the QMI EAP proxy a standalone lib

project frameworks/av/
56c7950 nuplayer: Fix incorrect state handling while shutting down a decoder
49a2379 libstagefright: Fix crash in convertMetaDataToMessage
a588850 audiopolicy: Fix for isStateInCall() do not return proper status
09fade8 httplive: Adjust seek time to last video IDR time
5bdf394 httplive: Check for NULL playlist in postPrepared
e914a34 httplive: Check for bandwidth switch only for variant playlists
086daa6 libstagefright: use SW AAC encoder for HE-AAC format
aa31cfa libmedia: Enable TrackOffload for more usecases
e47a66b libmedia: AudioTrack offload only for STREAM_MUSIC
efbf145 audiopolicy: Make sense of concurrency properties
1c4a922 libstagefright: Fix LPA default min duration
603d4bf audiopolicy: Fix DTS Eagle dependence on kernel
fe6ed20 cameraservice: Resolve message vs start/stop preview races
9d665ab camera: add ability for a device to specify MAX_CAMERAS
b55b927 stagefright: Remove deprecated FFMPEG config
57db9b4 Prevent reading past the end of the buffer in 3GPP
9824bfd Prevent integer underflow if size is below 6
889ae4a Fix integer overflow when handling MPEG4 tx3g atom
b1f2929 Fix integer underflow in covr MPEG4 processing
7ff5505 Prevent integer overflow when processing covr MPEG4 atoms
ac27b63 stagefright: Move a bunch of FFMPEG stuff out of here
d562715 stagefright: Add support for loading a custom OMXPlugin
7533421 audio: Reduce logging verbosity
b2eb385 Acodec: Add interlaced video support
1a4c727 audio: fallback to SW decoder for video clips
38a308c libmedia: restrict nuplayer from using track offload
5dd0f80 libstagefright: back off exynos4_enhancements HWC_HWOVERLAY usage
143ed19 Revert "libstagefright: free mMoovBoxBuffer"
4c6d30b audiopolicy: Add msm8994
775c557 stagefright: ffmpeg: Slightly raise the threshold for the ffmpeg scanner
8a85fea nuplayer: Fix incorrect audio resume time during seek
4f6010d stagefright: Fix issues with software decoders
96e0621 Nuplayer: During flush operation flush audiosink
4f9390d audiooutput: Serialize access to AudioOutput

project frameworks/base/
f98f28b SystemUI: update to use new Profiles LockSettings obj
beb92db systemui: Support remote expanded style.
86be4a4 SystemUI: Add support for external bitmap icons.
8c41569 CaptivePortal : Ensure uri is not null
4590334 autobrightness: Fix the brightness dialog is not work when first enable auto-backlight
9d5132c policy: Remove references of Profiles in android.policy.
bc8153c Duplicate Alarm: Fermium == Argon
c16d6d8 Remove duplicate alarm
ba23953 CustomQSTile: Check for bad identifier in getTitle()
c75bede PackageManager: copy allowViaWhitelist flag for perm trees
e8c264c systemui: Fix various issues with transparent bars
ef7ae6d wm: Underp WindowManager flags
51d5aa9 camera: Unbreak the extended face detection code
5b7f046 ActivityManagerService: Don't export 'system' process in running app list
c6076a2 systemui: move dock battery level views outside systemicons layout
393f27e qs: initialize day temperature in livedisplay tile
d4b81fc SystemUi: Respect shouldCollapsePanel when handling onClick.
cdb3392 framework: add config_ledCanPulse overlay setting
6b465eb Automatic translation import
e3e9428 pm: remove stale permissions
c4204b5 SystemUI: Crash fix from bad camera values.
3b54f46 base: check nullability of ConnectivityManager#getNetworkCapabilities()
845f38c Only clear icon cache when theme/icon pack applied
198a4c3 Add Sound Panel to Power Menu (Part 1/2)
fd1b856 Guard in short-circuit evaluations for stringSplit methods.
062dacb CYNGNOS-489: Fingerprint: Fix concurrent mod exception when getting Fingerprint list
4f26eac Fix GPS for old GPS HALs
9d87f94 SystemUI: fix battery icon jump on qs expand
20531af Automatic translation import
87ba316 PhoneNumberUtils: Add rewrite rule for CDMA networks in Ukraine
192d718 SystemUI: update notification clipping when reset
1d206df SettingsProvider: Update action for Profile picker.
d7f031a Fingerprint: Add break after MSG_REMOVED
f3c64cc Authenticate When Keyguard Resumes From Camera
c8ff1a9 Lazy Fix: "More Settings" localization
d012b00 livedisplay: Round values up
675f662 Track current user id in ThemeService
d8c40f5 Fix mounting of non-FAT formatted SD cards (1/2)
5565e08 MediaScanner: Add support for default ringtones per sim
e228c96 Revert CAF's default system sound settings
aa7695a MediaPlayer: Add multi SIM ringtone support
522e499 livedisplay: Fix issue where settings weren't applied
e5c1917 CaptivePortal: Remove captive_portal_login intent-filter
bc85f5e CaptivePortal: Assert dataUri to prevent possible NPE
346ac31 Revert "Bluetooth: Check for mPanservice before changing tethering state"
6d9989c NavigationBarView: Set buttonWithTagVisibility for Search
773e1f8 Automatic translation import
7633157 Keyguard Fingerprint: Send Unlock Stats
0e2fbb8 SettingsProvider: add overlay for SWAP_VOLUME_KEYS_ON_ROTATION
16d4d50 Fix build break introduced in 83b589ec9c743174ac473622adb3f759e9d598af
97327e4 systemui: restore space between clock & battery
83b589e Update indonesia country code in PhoneNumberUtils
c1019bf When calling indonesia using +62 prefix while already in indonesia, replace +62 prefix with 0 (CDMA only)
01c3ea0 core: Continue stripping out Profiles related code.
7c1ee7b Account for cmsdk resources when attaching theme assets
116dedc androidfw: Declare and load cmsdk resource package w/ id.
8fec3eb core: Factor out profiles related resources.
1d1f5f0 systemui: fix battery text level visibility
c9561a3 Fingerprint: Add getNumEnrollmentSteps [1/2]
1f0667a qs: fix NPE in visualizer tile
51d76f9 Keyguard Fingerprint: Lock immediately when fp is used [1/2]
71fe5db SystemUI: more keyguard visualizer tweaks
1ca33c1 Improve dock battery strings
e8604c8 msim: Fix saving default sim from select SIM dialog (1/2)
672fa1e WallpaperManagerService: use a single file observer
ba6dd62 base: Fix RESET_BATTERY_STATS permission
910397f base: dock battery
c2614be Fingerprint: Vibrate device.
2a80ec9 SystemUI: fix keyguard unlock drawable not updating
d2d714a Fingerprint: Get current user id via Process.myUserHandle()
3643d91 Add fingerprint to DB before calling clients
121fb1e [1/2] Camera button support
1b34a5a Fix keyguard wallpaper issues
afd5ad9 Keyguard Fingerprint: Don't cancel if device doesn't have the feature
bae5505 SystemUI: Add uses-permission for fingerprint
ba9c981 Fingerprint: Secure the dump
213331f Remove memory leak in PersistentDataBlockService jni
5303b54 DO NOT MERGE Fix JNI global references leak in AudioEffect
af6d9b9 Avoid AsyncTask ThreadPool leak in RecentTaskLoaser
eff323b backup: Fix a system server crash
e5cddac Buttons: Launch camera activity instead of BroadcastReceiver
8cba8af Even more duplicates
1d4e84e Rewrite Keyguard Visualizer
0686de9 Add fingerprint permission [1/2]
bd62a43 Add a few more default QS tiles
4b1337e livedisplay: Fix outdoor mode detection
b1d1b1a Barrier only messages shouldn't prevent the idle handlers from running
a263cc2 Add Process IOWAIT info to ANR dump
80f14ac Avoid ANR loop because of queued-up ANR runnables
4587c32 Use isolated thread to perform onStart()
ae57863 SystemUI: dismiss brightness slider on screen off
f3fbf88 Fingerprint: Reset state when client cancels
9b3d0c9 Keyguard: Increase time to show hint texts
699de3b Keyguard: Add fingerprint icon to the bottom view
c109747 SystemUI: Fix FC when mHandler is null
945a762 DO NOT MERGE Don't take flags when creating app widget config activity.
9b7da08 Remove implementation of deprecated method.
0488c4f Make Bitmap_createFromParcel check the color count. DO NOT MERGE
c365c2f Do not paint shadow if outside of the clip area
1ddb76f Add Asset management support for fonts.
b9bad64 Mark persistent apps as such when the ProcessRecord is created
912c1a7 Revert "Wait until the Keyguard is drawn to dismiss the boot dialog."
3f2a0e7 Store manifest hash code in PackageParser.Package
59a42f4 Keyguard: Show retry text on unidentified fingerprint
6831615 SystemUI: fix clock jumping when expanding QS from lockscreen
7052bad Keyguard: Show fallback after 2 failed auth attempts
a6fe97c Keyguard: Authenticate with fingerprint
332f903 Automatic translation import
1d11593 Fingerprint: disallow API calls when fingerprint is not available
1718ee0 Wait until the Keyguard is drawn to dismiss the boot dialog.
e52c239 WhisperPush: allowing whitelisting of needed framework permissions
8889f49 Add default for Settings.System.DOUBLE_TAP_SLEEP_GESTURE.
4f965c5 SystemUI: recalculate clock position on removing empty shade views
b1e3b8c Enable fingerprint option in Settings [1/3]
a6e670d Fingerprint [1/2]: Numerous Fingerprint Improvements
a5c551d density: do not apply to virtual displays
673fc49 SystemUI: hide navigation bar faster in SetupWizard
dc4e37b Don't inflate new phone states on callbacks.
aa8ad23 Clear callback handler queue when unregistering a phone state listener.
28258a1 Stop checking for resources.arsc in shouldCreateIdmap
c1fad89 frameworks: Factor out Profiles API to CMSDK
8d9044c SystemUI: fix recents task view height calculation
548ee80 SystemUI: don't launch visualizer before we are attached
49d68f9 return default density only for primary display
8a649c1 alarmmanager: Add sanity checking for elapsed_realtime alarms
829a047 Rotation related corrections
35b182b QSTileView: fix label recreate order
4de351e SystemUI: be more event driven in keyguard visualizer
d946b22 Fingerprint: Make the existing FingerprintService semi-useful.
ff77667 SystemUI: workaround for visualizer flash on track change
d2f90f5 SystemUI: dynamically generate visualizer color
b515114 alarmmanager: Reduce calls to elapsedRealtime()
290b5fb Fix a GL error leak issue
5a98695 SystemUI: visualizer state improvements
52a01e5 Don't use the SPN_STRINGS_UPDATED broadcast.
d370ca5 Recalculate emergency after adding or removing mobile controllers.
7553b92 Remove some useless code in KeyguardUpdateMonitor.
899ef6c Optimize GPS property reloading.
3e9f683 Add sms short codes for Indonesia
dc6c43f SystemUI: fix dpad arrow keys after rotation
837b967 Revert "base: zenmode: add 90 minutes downtime"
3a26922 Fix LiveDisplay notification.
d596ba7 SystemUI: fix visualizer tile initial state
165174e Frameworks/base: Add removeAll for ArraySet
0e734d1 core: Protect against system server take down on empty tile order.
a6b40de Automatic translation import
4cd97f7 Default time format is hard coded to 24
f166866 Revert "Determine default 12/24 hour time format setting from locale."
462c9b9 base: zenmode: add 90 minutes downtime
1cba30a wifi: Allow Settings to retrieve country code (2/3)
25ea5bb base: wifi priorities
6a5a1d8 Profiles: fix mute ring mode not applying
7fa62bb themes: Load icon packs outside the big lock
c108038 Improve dynamic tile strings
dc2db5a base: dynamic tiles
1fc5382 qs: use external resource package for custom tiles
5d1a70a KillProcessGroup on background thread
d65899f Revert "Kill process asynchronously on updateOomAdjLocked."
3e56e26 Fix overflow/underflow problem in comparison
0bb5525 Fix bug regarding the comparator sorts Alarms into increasing time order.
d109477 am: Fix delayed GC merge damage, again
72624de SystemUI: fix navbar dpad arrow keys regression
4a9b471 themes: Fix strictmode warnings
df6bcfe AudioService: don't launch music player while in call
6525773 Close cursor after getting supported components.
0365da6 SettingsProvider: turn off mobile data roaming by default
7ad154e PackageManagerService: Don't attempt to dexopt platform-res.
4409419 Call recording encoder/format choice 3/3
77a20f8 Show reboot dialog using themed resources
526fa6d Get themed resources in KeyButtonView
279e385 SystemUI: hide blur when showing keyguard media
15fd4f9 Properly animate SIM PIN entry screen transition.
53445ef Revert "fix bug about view cache in RemoteViews"
0b7175c Handle case where profiles.xml was partially saved
9f38789 SystemUI: Expose values in status bar expanded header
ceaeeb0 Explicitly declare which permissions can be granted via signature
7039e3b Allow permissions to be granted via whitelisted signatures
2b0b733 Density scaling: return device's default density
29b8274 SystemUI: don't reinflate search view on rotate
9173974 Revert "Fixes large number of thumbnails leads to low memory"
658a918 Enable ticker when heads up notifications are disabled
3aa55a3 Automatic translation import
e380da9 Fix USB intent warning on deviceAttached()
50acc80 ExternalStorageFormatter: pass whether to wipe internal storage

project frameworks/compile/slang/
79ee331 Merge tag 'android-5.1.1_r5' into cm-12.1

project frameworks/native/
c184010 sf: Restrict GPU tile render feature to MAX_LAYER_COUNT
0fe18ff SF: Enable context priority
7c2c333 Revert "Add OMX_AUDIO_CodingAPE and OMX_AUDIO_CodingDTS"
909ee77 Tuning compiler thread count for optimal application install times
6246d07 SF: Skip render-to-texture for color transforms
19e236c native: dock battery
916232e Enable fingerprint option in Settings [2/3]
941007a surfaceflinger: use Mutex timedLock instead of tryLock loop
7c9f0ca SF: Reduce resync samples without present

project frameworks/opt/chips/
ff733f5 Merge "More Chip: use pendingcount instead of counting again" into cm-12.1
bb65ca5 More Chip: use pendingcount instead of counting again
ca3c8d1 Apply anti-aliasing when drawing chips.

project frameworks/opt/colorpicker/
2a8218e Merge tag 'android-5.1.1_r5' into cm-12.1

project frameworks/opt/hardware/
0a583f1 cmhw: Add auto contrast support

project frameworks/opt/net/wifi/
1391ee9 Fix memory leak in WifiNative
8360d47 Merge "wifi: Allow Settings to retrieve country code (1/3)" into cm-12.1

project frameworks/opt/photoviewer/
7fd5361 Merge tag 'android-5.1.1_r5' into cm-12.1

project frameworks/opt/telephony/
e257295 telephony: read IMSI from CSIM if available in CDMALTEPhone
00239f1 Telephony: Apply SPN override for cdma SIM (RUIM)
1e9fa65 SIMRecords: Treat empty SPN fields as null and proceed with the fallbacks
79ba04a telephony: use IMEI as device ID when LteOnCdma mode is enabled
af066e1 msim: fix parse error when roaming with slot 2 only
67ea90e Send out a new SPN_STRINGS_UPDATED broadcast if the sub ID changes.
3500144 Revert "SystemUI can not receive intent"
b579636 Telephony : Ensure private numbers are blocked if block unknown numbers is enabled
6060db7 SystemUI can not receive intent
993931d Telephony: DDS switch oemhook message sent twice
76bcb1b Fix duplicate events received in DcTracker.
d41cf16 Check for DDS validity
7c8b934 Reject network request when DDS is invalid
b9b9458 Telephony: On demand DDS switch uses preferred sub
b760973 Ignore DdsRequest for non DDS network factory
d9097e7 Fix DDS switch issue from GSM to CDMA.
ba13040 Fix issue that DDS can not get back to primary sub and network mode shows incorrect in settings.

project frameworks/support/
fc5b106 Merge tag 'android-5.1.1_r5' into cm-12.1

project hardware/libhardware/
62520f1 audio: Notify amplifier HAL of device enable/disable
1d03c03 Fingerprint: Add getNumEnrollmentSteps [2/2]
bba9dff Fingerprint [2/2]: Numerous Fingerprint Improvements
77cd2f4 Fingerprint: add explicit authenticate actions

project hardware/qcom/audio-caf/msm7x30/
e2f1abd audio/msm7x30: fix -Wreorder warnings
48acedd audio/msm7x30: Silence LPA log spam

project hardware/qcom/audio-caf/msm8916/
c483a9f post_proc: remove unnecessary command size check
c89f5bc audio: Only allow non-legacy HAL

project hardware/qcom/audio-caf/msm8960/
39d5260 audio: Notify amplifier of device enable/disable
298039c audio: Refactor amplifier_set_device logic
2be3615 audio: Convert libaudioamp to audio_amplifier HAL

project hardware/qcom/audio-caf/msm8974/
2db9368 hal: Add support for Samsung dual-SIM implementation
aac6549 compress offload: use new sample rate representation.
f7bddec hal: Notify amplifier of device enable/disable
7a4cab3 hal: update input source type during open input stream
43db9f9 hal: Prevent de-routing in case the usecase doesn't share codec backend
397bd23 hal: Fix ANR if In-Call recording is started at end of voice call
813eb28 hal: Update pcm_open flag for VOIP
6be0bd5 audio: Modified atoi to atoll to convert large Numeric values
67221b2 hal: Convert libaudioamp to audio_amplifier HAL

project hardware/qcom/audio-caf/msm8994/
8d3b159 Add special case for stereo camcorder
b49aaff Merge branch 'LA.BF64.1.2.1_rb2.21' of git://codeaurora.org/platform/hardware/qcom/audio into cm-12.1
dabc25c hal: Notify amplifier of device enable/disable
b5ab239 hal: pass samplerate as is to tiny compress
406edba Merge AU_LINUX_ANDROID_LA.BF64.1.2.1_RB2.05.01.01.081.048 on remote branch
0fe80ca audio: Extend platform parser to allow device name aliasing
2eabacc msm8994: Remove bogus metadata
4c72158 Merge AU_LINUX_ANDROID_LA.BF64.1.2.1_RB2.05.01.01.081.045 on remote branch
51d2833 hal: Add option to use low latency as primary output
afe3bed hal: Invert more build flags
a4018a8 hal: Fix voice call recording for msm8974
0cf4659 hal: Invert standard build flags
eb91444 hal: Fix digital USB headset combo device
28ad56e hal: Add support for dedicated VoIP devices
aa958e9 hal: Fix sidetone sequence during voice call
10342db Merge AU_LINUX_ANDROID_LA.BF64.1.2.1_RB2.05.01.01.081.042 on remote branch
31ee81b hal: Clean up compilation warnings
c1d292b hal: Convert libaudioamp to audio_amplifier HAL

project hardware/qcom/bt/
39bd94b Bluetooth: Don't return in case external ldo is not present

project hardware/qcom/display-caf/msm8960/
8c77071 hwc: Bump up version to 1.4

project hardware/qcom/display-caf/msm8974/
6c4ceb1 Merge branch 'LA.BF.1.1.1_rb1.26' of git://codeaurora.org/platform/hardware/qcom/display into cm-12.1
8751e83 hwc: Handle DOZE_SUSPEND properly
2762d22 Merge AU_LINUX_ANDROID_LA.BF.1.1.1_RB1.05.01.01.042.041 on remote branch
cc12219 Merge AU_LINUX_ANDROID_LA.BF.1.1.1_RB1.05.01.01.042.038 on remote branch
f82a8c9 hwc: Ensure pipe unset is called before wfd commit

project hardware/qcom/display-caf/msm8994/
740d3fa Merge branch 'LA.BF64.1.2.1_rb2.25' of git://codeaurora.org/platform/hardware/qcom/display into cm-12.1
fc0ef18 Merge AU_LINUX_ANDROID_LA.BF64.1.2.1_RB2.05.01.01.081.051 on remote branch
08cfcc9 Merge AU_LINUX_ANDROID_LA.BF64.1.2.1_RB2.05.01.01.081.050 on remote branch
121462e Merge branch 'LA.BF64.1.2.1_rb2.22' of git://codeaurora.org/platform/hardware/qcom/display into cm-12.1
0115821 Revert "libmemtrack: Properly account for memory usage"
9b2766a Merge branch 'LA.BF64.1.2.1_rb2.21' of git://codeaurora.org/platform/hardware/qcom/display into cm-12.1
5995be6 Merge AU_LINUX_ANDROID_LA.BF64.1.2.1_RB2.05.01.01.081.049 on remote branch
6327813 Merge "gralloc: Fix RAW10 stride"
59fed77 Merge AU_LINUX_ANDROID_LA.BF64.1.2.1_RB2.05.01.01.081.048 on remote branch
3f97a60 Merge AU_LINUX_ANDROID_LA.BF64.1.2.1_RB2.05.01.01.081.045 on remote branch
bc86209 gralloc: Fix RAW10 stride
96d868c hwc: Limit BWC to content with height within 4092
ccc837c Merge AU_LINUX_ANDROID_LA.BF64.1.2.1_RB2.05.01.01.081.042 on remote branch
f5fb324 hwc: Handle layers marked as PROTECTED flag as secure
81c9dab Revert "hqd: Use MSM_VIDC_TARGET_LIST for Venus color format"

project hardware/qcom/fm/
3bfa6cd Automatic translation import
c6f9e52 FM: The collect channel disappear when quit FM
8cdc302 Automatic translation import
31d334e Automatic translation import
a82d69b Fix status text to reflect when FM is enabled.
8a1eda5 Automatic translation import
c918997 Automatic translation import
c639dcb FM: fix mRadioTextScroller usage in transmitter activity

project hardware/qcom/keymaster/
8e39456 keymaster: fix build for msm8994
f33d1ad keystore: Enable building on msm8992 and msm8994

project hardware/qcom/media-caf/msm7x30/
2349594 Revert "mm-video: Build video test programs with 'debug' tag"

project hardware/qcom/media-caf/msm8916/
26f4ba7 mm-video-v4l2: Remove useless build warning
09064da Merge remote-tracking branch 'caf/LA.BR.1.2.4_rb1.2' into cm-12.1

project hardware/qcom/media-caf/msm8974/
bbe4560 Merge branch 'LA.BF.1.1.1_rb1.26' of git://codeaurora.org/platform/hardware/qcom/media into cm-12.1
2ac4b3e Merge AU_LINUX_ANDROID_LA.BF.1.1.1_RB1.05.01.01.042.041 on remote branch
6d98023 Merge AU_LINUX_ANDROID_LA.BF.1.1.1_RB1.05.01.01.042.038 on remote branch

project hardware/qcom/media-caf/msm8994/
f0360d2 Merge branch 'LA.BF64.1.2.1_rb2.25' of git://codeaurora.org/platform/hardware/qcom/media into cm-12.1
503f3cc Merge AU_LINUX_ANDROID_LA.BF64.1.2.1_RB2.05.01.01.081.051 on remote branch
5cc61eb Merge "mm-video-v4l2: venc: encoder cleanup during error handling"
0b68978 Merge "mm-video-v4l2: vdec: change prefered color format default order"
236ff46 Merge "mm-video-v4l2: handle flush done as buffer_done and not as cmd_done"
e0f5de4 Merge AU_LINUX_ANDROID_LA.BF64.1.2.1_RB2.05.01.01.081.050 on remote branch
7b6fa49 Merge branch 'LA.BF64.1.2.1_rb2.22' of git://codeaurora.org/platform/hardware/qcom/media into cm-12.1
4e647f5 Merge branch 'LA.BF64.1.2.1_rb2.21' of git://codeaurora.org/platform/hardware/qcom/media into cm-12.1
f4f16e2 libc2dcolorconvert: Modified stride and size calculation
3215e70 Merge AU_LINUX_ANDROID_LA.BF64.1.2.1_RB2.05.01.01.081.049 on remote branch
394d7c6 mm-core: Limit number of NT mode audio decoders
28697a8 Merge AU_LINUX_ANDROID_LA.BF64.1.2.1_RB2.05.01.01.081.048 on remote branch
ebd8ff8 mm-video-v4l2: venc: encoder cleanup during error handling
ff52c24 Merge AU_LINUX_ANDROID_LA.BF64.1.2.1_RB2.05.01.01.081.045 on remote branch
1546fb4 mm-video-v4l2: handle flush done as buffer_done and not as cmd_done
6baa455 Revert "mm-video-v4l2: Add error handling in component_open"
ff836dd mm-video-v4l2: vdec: change prefered color format default order
81d3f15 Merge AU_LINUX_ANDROID_LA.BF64.1.2.1_RB2.05.01.01.081.042 on remote branch

project hardware/ti/wlan/
3c91c48 wl12xx: Fix compilation warnings
1cdbebc ti: Add interface_mtu request

project hardware/ti/wpan/
24da462 libbt-vendor-ti: add ssr_cleanup

project kernel/huawei/msm7x30/
37ca308 lowmemorykiller: adapt to vmpressure
7e3981a lowmemorykiller: Dump out slab state information
c4ffdb4 lowmemorykiller: Run the lowmemory notifier when killing
7282041 lowmemorykiller: use for_each_thread instead of buggy while_each_thread
db4039f lowmemorykiller: enhance debug information
e19337a lowmemorykiller: Don't count swap cache pages twice
ca02c73 android/lowmemorykiller: Account for total_swapcache_pages
cf3c891 mm: Add notifier framework for showing memory
92b1308 mm: vmpressure: allow in-kernel clients to subscribe for events
239bea1 mm, oom: make dump_tasks public
8f72990 lowmemorykiller: Do proper NULL checks
7aaa206f introduce for_each_thread() to replace the buggy while_each_thread()
430dd9e memcg: add memory.pressure_level events
c66b804 block: fiops ioscheduler core
d936396 HID: hid-multitouch: fix wrong protocol detection
971e8e3 defconfigs: huawei: Disable LOGGER
357c911 defconfigs: huawei: Enable CONFIG_USB_NET_DM9601
6b9f3b2 udp: fix behavior of wrong checksums
5a4785b Merge remote-tracking branch 'caf/LA.AF.1.1_rb1.18' into cm-12.1
57e906f subsystem: CPU FREQUENCY DRIVERS- Set cpu_load calculation on current frequency
bf1a6c1 suspend: Return error when pending wakeup source is found.
00fe9c8 Revert "epoll: use freezable blocking call"
e6b0855 input: aps-12d: On specific error cases reschedule work
5f415a7 u8800pro: Set correct default CPU frequency

project packages/apps/AudioFX/
56456fe Automatic translation import
4804487 Automatic translation import
a002264 Automatic translation import

project packages/apps/Bluetooth/
6ab1804 Automatic translation import
b473fdb Automatic translation import
030c315 Bluetooth: request audio focus on incoming call
24d0636 Automatic translation import

project packages/apps/BluetoothExt/
745ee46 Automatic translation import
85af06e Automatic translation import
9b7bdf8 Automatic translation import
5166471 Automatic translation import
7219889 Automatic translation import

project packages/apps/Browser/
fa6c57f Browser: add duckduckgo search engine to DE locale

project packages/apps/CMAccount/
cbec318 Automatic translation import
dff2d23 Automatic translation import
58f3401 Automatic translation import
8d801e6 Automatic translation import
993e456 Automatic translation import

project packages/apps/CMBugReport/
0696d01 Automatic translation import
165166e Automatic translation import
31ee191 Automatic translation import
4cbeab1 Automatic translation import

project packages/apps/CMFileManager/
7b09bb0 Made NavigationView reliant on FileObserver to keep up to date.
f328e4f [CMFileManager] Fix can't copy after disconnect with pc.
df55584 ANR Caused by passes over Data Set on notifyDataSetChanged()
85ff3da Secure Move: Check to make sure libtruecrypt correctly errored
9426b24 Fix Secure SD Card Entry to open folder.
c310a84 Refactored the ImageLoader a bit, so that it doesn't have trouble loading images.
118e4b1 Automatic translation import
3303817 Moved the sort of the data set off the UI Thread.
ba8d647 Automatic translation import
a7f33f3 Update launcher iconography.
84ff5ed Changed NavigationView.refresh() in onResume() of the activity to try to restore the original position.
b8aa362 Preferences: Move huge paragraph description to own item
707e828 ProgressDialog: Require user to explicitly use the cancel button.
e09d843 Editor: Handle content uri's in the editor
7310a29 Automatic translation import
8cd911b configurationChanged: Don't handle the orientation change in our main Activity
c283288 Secure Storage: Fix unlock button
b4d6b6e Easy Mode: Fix exit on easy mode screen
c6207b6 Android.mk don't build source components in tests/
a2f4a60 Automatic translation import
dad28ad ActionBar TextSelection: Prevent overlay of textfield
22b9eab Shell console: fix bug in shell output stream
1b15dff Automatic translation import
91c9e78 Fix parsing of shell command output regardless of encoding
9cd3ae0 Automatic translation import
215e746 Properly validate fields when resetting password

project packages/apps/CMWallpapers/
02551e7 Automatic translation import
779d8e3 Automatic translation import

project packages/apps/Calculator/
8253dcf Calculator: do not allow multiple decimal points in a number
1c0fcb2 Automatic translation import
142a29b Floating Calculator: Fix Hidden row of buttons
c6121ca Cursor: Keep visible for long numbers
51f90c4 Automatic translation import
64af337 Remove duplicate color.
57ceb53 Calculator: allow for deletion when selector is next to a separator
02acaf3 Automatic translation import

project packages/apps/Calendar/
5158d76 Automatic translation import
ab02bbd prepareForSave: Dont set time in allday events
a2a65e2 Automatic translation import
25f247c Automatic translation import
0ddae60 Automatic translation import
3b41700 Automatic translation import

project packages/apps/Camera2/
b25a825 Automatic translation import
6e1878e Automatic translation import
53d6854 Automatic translation import
3f22bec Automatic translation import
9fe4127 Automatic translation import
508637a Camera2: Fix Undo button behaviour
55e7a32 Automatic translation import

project packages/apps/CellBroadcastReceiver/
3f54d7c Automatic translation import
c1d075e Remove per-SIM CB configuration.
e594881 Automatic translation import

project packages/apps/Contacts/
d8a731c Automatic translation import
e2cc11b Automatic translation import
f81964f Automatic translation import
b267d4b Contacts: Fixed "%s" appearing in contact options in some languages
420be57 Automatic translation import
0b4714e Fix local account name display for groups.
63eb42f Contacts : Change 'up' actionbar indicator to a check mark in add/edit contacts
902c329 Remove arbitrary set visibility call
bed2845 Automatic translation import

project packages/apps/ContactsCommon/
91100e8 string validation: check if the string is empty
9e828a0 EmergencyContacts: Check if quickdial number is an emergency number
191c15a Automatic translation import
456de50 ContactsCommon : Add createStarredPhoneOnlyLoader
00325be PhoneNumberLookup : have the mk file hold its absolute path for easy inclusion
8911a8b Add generic hooks for contact info lookup based on phone number
49ff098 ContactPhotoManager - Add ability to fetch contact bitmap based on photo id
ec13cc9 CheckableFlipDrawable : Add getter for front drawable
9109519 Automatic translation import
68932a5 Automatic translation import
306c803 Automatic translation import
fb208f5 Add local phone account as a writable AccountTypes.
4a20fc4 Automatic translation import

project packages/apps/DeskClock/
f68291d Automatic translation import
d168d23 Allow theming numpad
0367965 Automatic translation import
d815eef Fix rescheduling of alarms that are snoozed
bc4da38 Automatic translation import
9c89be4 Automatic translation import
5419fe6 DeskClock: Refactor to point at Profiles in CMSDK.
3fec825 Automatic translation import
55fd70a DeskClock: fix behavior with alarms when device is off
d3c7e72 Automatic translation import

project packages/apps/Dialer/
3906b9a Automatic translation import
dd13faf Automatic translation import
473c0e1 Automatic translation import
3575201 Dialer: Enable Call Recording for Romania
8a7faff Fix Dialer FC on guest user with phone calls allowed
a5f3526 Automatic translation import
265e145 Automatic translation import
3571f5d dialer: better smart call string
0c4d805 Ensure the smart dial name matcher is initialized in onStart().
f81b428 Call recording encoder/format choice 1/3
f831b88 Automatic translation import

project packages/apps/Eleven/
b1bd912 Automatic translation import
6431924 Upgrade visualizer
1cd8c8d Automatic translation import
39dc0b6 eleven: fix invalid srt formats
0481caf Automatic translation import
7441c5d Dynamically generate visualizer color
3acc661 Automatic translation import
9b33f1a Automatic translation import
dc90042 AudioPreviewActivity: Better external audio previewing
90f1f8f Automatic translation import

project packages/apps/Email/
544e7ce Automatic translation import
1e53a30 Automatic translation import
b294161 Automatic translation import
aa11058 Automatic translation import
84e293f Allow saving attachments even if there's no intent handling them.
3afa9da Allow download of compressed attachments.
eeea1e1 Automatic translation import
2f399ed Don't cancel PendingIntents used for AlarmManager.
b12754d Optimize connection loss and re-gain behaviour.
8fc4de4 Refine thread handling.
a2383f8 Properly unregister alarm manager callbacks.
e2edd7c Use AlarmManager to schedule an IDLE connection restart.
0ddd7f3 Don't auto-register IDLE when gaining connection.
aa3af2e Do less work on IDLE refresh.
37466e2 Improve debug logging.
094f8e3 Automatic translation import

project packages/apps/Gallery2/
254c696 Automatic translation import
0930700 Automatic translation import
0e0c914 Gallery2: Intents for image/video directory viewing/picking
fe5101b Automatic translation import
9abe709 Photo Gallery widget: fix NPE in getViewAt
7a90da1 Automatic translation import
9c02ac4 Automatic translation import
f82af5f Automatic translation import

project packages/apps/InCallUI/
f75264d Automatic translation import
391936f Automatic translation import
2106d69 Automatic translation import
e99ddf8 InCallUI: Unbreak heads-up disabled incoming call.
a27f9ea Automatic translation import
062ec69 Revert "[2/2] InCallUI: let InCallUI handle proximity sensor for incoming calls"
a3d7205 Automatic translation import
a7cbcc8 Show waiting state in call title also for MSIM.
c0cad1e InCallUi: Mitigate redial/recent call double tap state loss.
40c053f Automatic translation import

project packages/apps/LockClock/
5defd30 Automatic translation import
652fb4e LockClock: Only show timestamp if it can fit
ad1d777 Automatic translation import
b84dc10 Automatic translation import
c71fdd2 Automatic translation import
3dc05d2 Automatic translation import

project packages/apps/Mms/
96ef304 Drafts: Fix instance where body of the message is lost.
b2f84fd Delete vcard mms on error
7ee29ed Add Subject: Fix subject crash
f844bc6 ComposeMessage: Improve performance with large groups
f3c52af Fixed KeyGuard not being disabled on second quickmessage
95fb3a4 Automatic translation import
c050969 Mms :  Don't load slideshow details for draft
de3c306 Fix detection of RTL language in 'from' field
d0fe151 Calendar Attachment: decode URI for file name
837db87 Automatic translation import
d655920 Mms : Ensure text mode supports multiple content-types
e63abd6 Drafts: Prevent duplicate drafts from being added
651cbbd Compose:  Hiding the "To" label when editing the subject
0e5e3aa Show Calendar Event attachment only if an activity can respond to the intent
e0d4d06 QuickMessage: Add shortMessage to inputType
86408dd Automatic translation import
f5164b3 Quick Message: Fix dual sim picker
9fc3f93 Enable heads-up style notifications on Mms app
c67b355 Contact vCard: Dont crash if contact that is sent no longer exits.
da1502d Automatic translation import
ac26093 Automatic translation import
f901e38 Expose message link text color
4bded0c Automatic translation import

project packages/apps/Nfc/
9feec31 Automatic translation import

project packages/apps/PackageInstaller/
50161ae Automatic translation import
5040ee6 PackageInstaller: add hook to manage packages via PRE_BOOT_COMPLETED event

project packages/apps/PhoneCommon/
82b70cd Automatic translation import
813e946 Automatic translation import
95d5378 AnimUtils : clear listeners when animation completes or is terminated
d8b2750 Automatic translation import
0076ca8 Automatic translation import

project packages/apps/Profiles/
4eeed27 Profiles Trust: respect DPM; use new LockSettings
f854275 Profiles: Refactor to point at Profiles in CMSDK.

project packages/apps/Settings/
4bf4642 Settings: use new LockSettings
b111233 Settings: continue factory reset if user leaves activity
1d2d8d4 Settings: Strip out profiles global actions menu items.
9c2c01b Settings: fix a few color picker inconsistentcies
bee2fdd Don't allow deleting last remaining fingerprint
54f4854 Settings: don't crash when dismissing FRP
1f6f287 Settings: make FRP wipe dialog not cancelable
eb04e7c Disable sim toggle switch if preference is disabled
a49625a Settings: display light pulse dialog settings conditionally
50e5ffd Automatic translation import
48abc1c Settings: Long Term Orbits (LTO)
26d718e Add data connection toggle for MSIM
cdeeafe Remove use of "firmly" from fingerprint strings
24d6dba Add Sound Panel to Power Menu (Part 2/2)
b44e7ad No purchase confirmations for fingerprints at this time
698a3a9 Check for null activity before calling getSetupBar
9ec75f3 Revert "Settings : Add contributors word cloud"
fbed891 Don't include all resource densities
8237205 Settings: Hide radio band selection based on config Ticket: RENDANG-355
a6a7df4 Settings: add fallback strings to device versioning for metrics
9f3cdd0 Automatic translation import
b792aef Fix Battery % display in saver threshold
c241e9a Settings: add Kiev time zones to picker
c11cd53 Settings: Update profiles settings dashboard icon.
9e5fdb6 Settings: Make sure we're getting the instance of ProfileManager.
929f527 Setup: Call setUseFingerprint() when enrollment finished
7631a86 Settings: fix reversed name/id fields in metrics
8f5c0e5 Remove hardcoded textAppearance for better theme support.
7680a06 Fix config_proximityCheckOnWake setting handling
c8ccfc8 MasterClear: fix FRP wipe crash
79e571f Keep screen on during fingerprint enrollment
6c9cb8b Protected Apps: Monitor unlock status
b0cec6d Settings: fix setting light FC
5e7a3f0 Fingerprint: Include "Fingerprint" in the unlock title
7935167 Fix aliasing in FingerprintProgressBar
cc98438 Fix navigating fallback security via setup wizard
12c3b4e Fingerprint: Match Enrollment UI with SetupWizard
fe076e3 settings: Fix livedisplay settings
46b8b55 Fingerprint: Cancel timeout if user leaves enrollment
ceef03d Use theme_accent for manage_fingerptins_primary_color
827f749 Remove manage fingerprints from enrollment setup
33998c2 OOBE: Set next label when fingerprint enrollment done
f0759c9 Add LOCKSCREEN_BIOMETRIC_WEAK_FALLBACK to fallbackIntent
8b5f667 Remove unused xml
a8c4e44 Automatic translation import
e0e7a64 Set untranslatable
3c2f3e5 Add fingerprint enrollment stats
b57b79d Add SetupManageFingerprints to setup wizard flow
478ccf4 Cancel error timeout when enrollment finished
b46aee4 Settings: hide light pulse settings if not available
e134666 Settings: Point to classes within cmsdk.
97494e0 Enroll fingerprint via SetupWizard [1/2]
38a933b Show error state when fingerprint read times out
8a8121a Only show fingerprint for primary user
a03f2d2 Keyguard Fingerprint: Lock immediately when fp is used [2/2]
5b1d69d Improve dock battery strings
7003a4d Settings: update community metrics
2709976 settings: dock battery
e6e6b62 Fingerprint: Fingerprint enrollment
ef0c34f Fingerprint: Add summary text to 'manage fingerprints'
b733f0a [2/2] Camera button support
5e3695e Add fingerprint permission [2/2]
0cbb3cf Settings: Add config for not allowing calls/sms being set to > slot 1
198a64f Make preferred install location option configurable.
51b8cad Settings: Remove Performance Settings
2610125 Fix patch derpage for fingerprint settings
17942d9 Automatic translation import
95bf6ff Settings: use WhisperPush v2 if it is installed in place of v1
45d1789 Show dialog if max number of fingerprints has been reached
c82cafa Rename/Delete UI in fingerprint list
aa16f13 Enable fingerprint option in Settings [3/3]
a80d3c4 Settings: add wifi ap dialog 'show password' default overlay
9e37bb6 settings: Fix developer options crash when mBackupManager is null
f6131d1 Settings: Refactor to point at Profiles in CMSDK.
74d8211 Settings: Make the Wifi regions translatable
7e7a8b9 Settings: fix confirm pattern crash on rotate
d0bc382 Remove stray file
8e6a1c3 Automatic translation import
25f5a16 wifi: Allow configuration of country code for wifi (3/3)
f1e81f5 settings: wifi priorities
a83dfba settings: dynamic tiles
c3c36c2 Avoid SElinux denial accessing SIM card lock
4646bac Avoid SElinux denial accessing IMEI information
9c1236d SecuritySettings: Assert the instance of KeyStore before use
ef0c7e7 Settings: persist profile dialogs while rotationg screen
db4845a Settings: Ensure fragment is visible before updating footer
616453b Settings: Disable mobile network settings if sub is invalid/unusable.
03c1704 Don't clear cache on null UiDetailProvider
d866828 BatteryLight: Reset all settings back to default
34a4f63 Settings: Fix HighTouchSensitivity & TouchscreenHovering
da9d4f7 Automatic translation import
9585cba MasterClear: update UI

project packages/apps/SetupWizard/
1d26db1 SetupWizard: add Kiev timezone to match Settings
c7a58bc Automatic translation import
c92c4b6 SetupWizard: check if mobile data is enabled from telephony API
c10e45a Automatic translation import
c78801e Reword strings on FingerprintSetupPage
6d93813 Move fingerprint setup to end of OOBE
eff7427 WifiSetup: Pass the correct componentName and data for captivePortal
79f63d2 Automatic translation import
1125b8d SetupWizard: Fix translatability
b28f9c0 Enroll fingerprint via SetupWizard [2/2]
a1c8217 Automatic translation import
ee89d29 Clarify touch event consumption logic
e8ae2d7 Automatic translation import
b31cb54 Fix incorrect retrieval of SIM Network Operator.
b72e820 SetupWizard: protect against IllegalStateExceptions in telephony
ffc0dbd SetupWizard: add overlay to uncheck cyanogen theme option by default
c5e926d SetupWizard: Add hook to finish setup for CTS automation
1fc47a0 SetupWizard: allow FINISH_SETUP to be granted via whitelist
761381f Automatic translation import
b7c5182 SetupWizard: Ensure setup complete flags are set for secondary users

project packages/apps/SoundRecorder/
2a7499b Automatic translation import
279e7c3 Automatic translation import
6fc6dc6 Automatic translation import

project packages/apps/Stk/
7a6bd77 Automatic translation import
55c1a04 Fix the SIM1 launcher
b9b184f Automatic translation import
73dd243 Revert "STK: use single icon as per latest AOSP 5.1"
f7df6b5 Automatic translation import
2f91312 Automatic translation import
4f4b502 Automatic translation import

project packages/apps/Terminal/
898ddda Automatic translation import
70bf0bf Automatic translation import
a7623a0 Automatic translation import

project packages/apps/ThemeChooser/
077590e Automatic translation import
7eb9618 Automatic translation import
255d0cf Update iconography.
4c096d3 Automatic translation import
20b9f90 Automatic translation import
d72c46d Automatic translation import
86a960a Add CleanSpec.mk to fix the build errors after UI update
b21b233 Automatic translation import

project packages/apps/Trebuchet/
7d44677 Do not collapse Settings panel when reseting overview mode
8da9f10 Update default workspace to reference latest browser.
86dd55e Automatic translation import
53b6e9d Show apps as unavailable when on unmounted storage
c7b06dd Automatic translation import
a433e1d Trebuchet: fix voice button proxy
0b93e24 Loader: use INVALID_RESTORE_PAGE to avoid unnecessarily synchronizing
171a743 Wallpaper: Allow multiple partners to be loaded
d2e4bae Launcher: Close OverviewMode when transitioning back to Workspace.State.NORMAL
5e950d2 Launcher: Close open folder when transitioning back to Workspace.State.NORMAL
2ee7cce Folder Layout Revision
9711ba2 Protected Folders: Prevent the folder name from covering the toggle
16570fb Fade Adjacent Screens: disable this feature for App Drawer (paged)
926df56 Automatic translation import
270da93 Transition Effects: stack transition effect
1ac777c FocusHelper: handle NPE with when getting workspace child
aa2cb4a Trebuchet: display search widget search box if available
db86a7f Badge: Check count on bind
580f4f4 Automatic translation import
769cdc7 Update default workspace configuration.
31559ae Hide workspace shortcuts during binding when AllApps is shown.
b04fdb1 Automatic translation import
cae9521 Fix unintended dynamic grid resize side effects.
e806def Trebuchet: Fix popupMenu behavior and clean up old code.
e963932 Don't load title from intent if title loaded from DB
8de4b98 Scrolling: Fix fade in workspaces from ignoring us
92bffe8 Trebuchet: FloatMath is deprecated in API22
f418219 Automatic translation import
80dea15 Trebuchet: Fix bug with removing items from folders

project packages/apps/TvSettings/
c4c493e Automatic translation import
07727f0 Automatic translation import
5121874 Automatic translation import
4574978 Automatic translation import
60e6e26 Automatic translation import
64bc3e9 Automatic translation import

project packages/apps/UnifiedEmail/
86a1325 Don't assume that a string isn't empty
24fd565 Automatic translation import
247e1e6 Automatic translation import
e8e14aa Automatic translation import
1bb85d9 Automatic translation import
0068c4a Automatic translation import
435ff6a Automatic translation import

project packages/inputmethods/LatinIME/
02c7354 Automatic translation import
d887a71 Automatic translation import
27f8abb Automatic translation import
33da3c2 Automatic translation import
fa184cb Automatic translation import
589267d Add support for Bépo keyboard layout

project packages/providers/DownloadProvider/
5d870ac Automatic translation import
4bf2413 Automatic translation import
4d94436 Automatic translation import
4359b2e DownloadManager : Only remove stale id if download is not deleted
f326c62 DownloadManager: allow ACCESS_ALL_DOWNLOADS to be granted via whitelist
5f0bb34 Automatic translation import

project packages/providers/MediaProvider/
5ad1eeb Screenshots info is not updated when device is plugged in MTP mode
646d632 Fix mounting of non-FAT formatted SD cards (2/2)

project packages/providers/TelephonyProvider/
fbf5822 Automatic translation import
aa98e82 MmsProvider : Add ability to get thread information in search
d8da02b TelephonyProvider : Add sub_id to ICC columns

project packages/providers/ThemesProvider/
eccabad Automatic translation import
2e004d0 Avoid OOME when generating many wallpaper previews
b016009 Automatic translation import
6edce49 Automatic translation import

project packages/services/Mms/
3e462bf Automatic translation import
f9c331a Automatic translation import
bcfd519 Automatic translation import
9193b7e Automatic translation import
ad83633 Automatic translation import

project packages/services/Telecomm/
b5f26be Automatic translation import
235e20b Telecomm: Support Samsung Dual Sims Phone phone_type switch
a3664a5 Automatic translation import
9f46b9b Merge "Update to latest api level" into cm-12.1
bcea2b8 Automatic translation import
c023867 Update to latest api level
d5e706b msim: Fix saving default sim from select SIM dialog (2/2)
9cf9699 Automatic translation import
9dcf39f Telecom : Add callInfo provider abstraction
b537713 Automatic translation import
2be100b Telecom : Remove null check for blacklist
6e7ab5e Telecom: don't set incall state when call was disconnected
f747e94 Automatic translation import

project packages/services/Telephony/
cd0e4f2 Display the correct strings for network type summary
be0b0a8 Automatic translation import
d2ea6d8 telephony: fix APN msim issue where both sims show the same APNs
49fba8d Automatic translation import
d8be3e7 Automatic translation import
5f87833 Rewrite network type summary handling
fe084f7 Telephony : Add support for config_hardcodeDefaultMobileNetworks
07866b3 Automatic translation import
0e1355e Automatic translation import
7979140 Telephony: Add roaming mode options to mobile network settings
73453a8 Call recording encoder/format choice 2/3
48ed985 Automatic translation import

project packages/wallpapers/Galaxy4/
47835af Automatic translation import
5cf246b Automatic translation import
0cc4e55 Galaxy4: Force 32bit
3eea2df Automatic translation import

project packages/wallpapers/HoloSpiral/
0085554 HoloSpiral: Force 32bit

project packages/wallpapers/MusicVisualization/
621fdf5 MusicVisualization: Force 32bit

project packages/wallpapers/NoiseField/
9084d74 NoiseField: Force 32bit

project packages/wallpapers/PhaseBeam/
935ad53 Automatic translation import
ae59914 Automatic translation import
185c9a3 Automatic translation import
f1b3336 PhaseBeam: Force 32bit
a2fe1f4 Automatic translation import
c5fc571 Automatic translation import

project packages/wallpapers/PhotoPhase/
6b88ce2 Automatic translation import
f65b740 Automatic translation import
553bd98 Automatic translation import
335829c Automatic translation import
5a93453 Automatic translation import

project prebuilts/cmsdk/
7c8cf6f prebuilts/cmsdk: Publish new version of future-release cmsdk.
0f1f24a cmsdk: @hide PARCELEABLE_VERSION.
bb7498f prebuilts/cmsdk: Update api level 1 for hotfix.
e281aae cmsdk: Update bleeding edge sdk for recent changes.
a423d83 cmsdk: Update latest api text for recent changes.
9bf4553 prebuilts/cmsdk: Rewrite current cmsdk version (API level 1) for hotfix.
6ead612 cmsdk: Update for future* cmsdk changes.
d9c2662 prebuilts/cmsdk: Make sure readme is markdown format.
5ec9336 cmsdk: Fix spelling error.
1a66ba2 prebuilts/cmsdk: Update for API level naming.
aefbc1f prebuilts/cmsdk: Create and update 2nd api level text files.
279b0c0 prebuilts/cmsdk: Update perms file for API level 2.
7701364 prebuilts/cmsdk: Update readme for perms.
fc45eab prebuilts/cmsdk: Update readme.
74e87d7 prebuilts/cmsdk: Create new future-release blobs.
5bff108 prebuilts/cmsdk: Update API text for API level 1.
819c312 prebuilts/cmsdk: Add prebuilt jars for cmsdk.
db9ab1a prebuilts/cmsdk: Add api text files for API level 1.
62a6bfd prebuilts/cmsdk: Add declared permission info for API level 1.
cc52a1d Initial empty repository

project prebuilts/gcc/darwin-x86/x86/x86_64-linux-android-4.9/
c0371ef Update gold to build #2098274.

project system/core/
d2d26ff healthd: Add secondary backlight path support
4988584 init: Add a "starting" state for services
58e24e4 healthd: Support QC2.0 type charger
813e0a0 Added umount to init
b0161ae libutils: Improve support for POSIX timers
fe93cfb healthd: dock battery
a213c36 Charger: Add font to show real battery capacity in charger mode.
e05665a Add Wileyfox VID part 2
429e98c Add Wileyfox VID
b6ebd65 healthd: allow custom charger
655650d Mutex: add timedLock() method
cd24260 Provide better advice on using gdb with debuggerd on crashed applications.

project system/extras/
5524958 make_ext4fs: workaround for a glibc scandir bug
60a6420 fix keystore_signer
ad697d2 make_ext4fs: Fix mac build

project system/extras/su/
afd9cff su: allow init to automatically restart daemon

project system/vold/
e8ac892 Change lseek to lseek64

project vendor/cm/
bec1e57 Clean up MEO/TMN APNs
8b5c2c0 Remove 'preferred' no-op
c1f717f Update APN for China Telecom
00eb9ce Add a bash completion "--force-sync" for repo sync
8d2b2c7 Update #comment to reflect removal of /data/local/userinit.d/ support
bf1bcdb Specify the maven-dependency-plugin version directly so as to force Maven 3.0.5 to use the correct version.
4397d1d vendor/cm: Introduce update-cm-prebuilts-latest-public-api.
5dd3371 vendor/cm: Clean up paths to known files.
7135af8 Fix Rogers APN
bbeb27c APN fine tuning
9bf517f Hack in support for the old version of Maven that Ubuntu apparently ships with
d5420c0 rendang: Remove unwanted APNs
5a6bda2 CYNGNOS-454 - Fix config_preferred_apn Overrides
f208523 sepolicy: system_app: Remove performace setting related entries
2254bba Yet another massive APN list
bcb6d98 vendor/cm: Bump cmsdk version.
7c96869 cm: Update properties and libs for stagefright-plugins
c6d0ab5 Updated APN for Austrian Carrier Yesss.
b1f4115 Prevent Maven target from grabbing transitive dependencies
71983e8 Additional APN cleanup and modifications
c38581c Thou shalt not nano
9dfe560 Vendor: Fix "mts" carrier password
a0040ca vendorsetup: Handle new jenkins build parameters
3f7699f Additional European MVNOs
015d4fd Massive APN Update
4c4e428 vendor/cm: overlay start for ProfileService in external framework.
d515adc Remove obsolete /cache/dalvik-cache stuff from init.local.rc
0c80c8c Fix Sprint 3G
51fd842 vendor/cm: Represent as CyanogenMod API's
3314aac vendor/cm: Remove search widget from developer docs.
be48647 vendor/cm: Point to proper prebuilts/cmsdk directories.
ea32668 Support downloading from Maven
5970250 cm: Update stagefright-plugins depdendencies
617261e Revert "cm: Add import for prebundled APKs"

project vendor/cmsdk/
6b7fd5f cmsdk: Update current api text files.
fa82ebb cmsdk: Support deleteIntent and remove tiles when packages change.
e84d656 Profiles: add LockModeSettings
bd5230a cmsdk: Add support for remote views in expanded styles
25daf55 cmsdk: Add functional manual and unit tests for new setIcon
d618397 cmsdk: Create new setIcon method for utilizing bitmaps
e58c96e cmsdk: Make sure we're writing ProfileTrigger values as typed array.
b8614dc cmsdk: Fix Profile parceling for custom objects.
e29548d cmsdk: Update tests for recent builder changes.
ea3bc16 cmsdk: Make sure we're defauling shouldCollapsePanel to true.
d2bc093 cmsdk: Update manual functional tests for shouldCollapsePanel.
5aa4db2 cmsdk: Add unit tests for shouldCollapsePanel
3290540 cmsdk: Add method for shouldCollapsePanel.
ff70beb Automatic translation import
f68c6c7 cmsdk: Hide PARCELABLE_VERSION constant which varies between releases.
a276a41 cmsdk: Update api text for recent changes.
dbed0bf cmsdk: Add tests for StatusBarPanelCustomTile parceling.
33a24ad cmsdk: Declare a parcelable header.
5ff5e10 cmsdk: Make sure we're not including source from internal package.
f12419a Automatic translation import
75cd945 cmsdk: Update intent action extras to match new namespace.
02e761f cmsdk: Fix javadoc comment for CM_VERSION_CODES.
ce52da6 cmsdk: Update api files for intent action change.
af4e7b4 cmsdk: Update PROFILE_PICKER intent action.
c67a9eb cmsdk: Clean up constant linking for javadoc.
06fc449 cmsdk: Return UNKNOWN for impossible sdk ints.
6714bfe cmsdk: Add documentation for validating API level.
577fe6a cmsdk: Add copyright header for ProfileManagerTest.
d848990 cmsdk: Add functional manual test for custom uri publish tile.
32e97d8 cmsdk: Add unit tests for CustomTile parceling.
1f5ae92 cmsdk: Add simple profile manager tests.
662628a cmsdk: Add unit tests for Profile parceling.
acc8708 cmsdk: Add unit tests for versioning with os.Build
e341fb2 cmsdk: Fix Profile parceling.
e953794 cmsdk: Add CMStatusBarManager and CustomTile.Builder tests.
ca648dc cmsdk: Update profiles functional tests.
c9295fb cmsdk: Clear calling identity when resetAll is called.
f9ec3a4 cmsdk: Add boysenberry to api text.
a7fb315 cmsdk: Name api level 2 as boysenberry.
6352497 cmsdk: fix cannot create handler
eddb89c cmsdk: Update api text files.
e3ad391 cmsdk: Target 2nd API level on documentation generation.
6f58446 cmsdk: @hide everything relating to ProfileGroups, until complete.
5c8fe31 cmsdk: Update profile settings documentation.
a7579da Automatic translation import
cf0bfd3 CMSDK: Begin documentation and testing for profiles.
125c899 CMSDK: Utilize CMSDK_PACKAGE_ID.
6e46829 CMSDK: Introduce factored out resources from framework.
1ba6ee2 Automatic translation import
cc97903 CMSDK: Make sure to initialize ProfileTriggerHelper.
4334b3d CMSDK: Introduce Profiles API from frameworks.
4e081ae CMSDK: Update iconography for resource package.
f1f9f25 CMSDK: Only target specific packages for checkapi.
3ca85b3 CMSDK: Add SINCE API level for docs.
c8b2fba Automatic translation import
635f8f1 cmsdk: notify new listeners all registered custom tiles
08a3470 cmsdk: customtiles: allow load resources from external packages
6b9dbb2 Automatic translation import

project vendor/huawei/
44e9e96 u8800: Update wifi module
ab6e65d u8800: Update wifi module

```