I recommend you to use Free and Open Source speech synthesis systems.

For the first Linux version, RORI uses [mimic](https://github.com/MycroftAI/mimic). The issue to track the progress of the usage of the speech synthesis is here: https://github.com/AmarOk1412/rori_linux_client/issues/4

# Future plans

+ [ ] Switch to https://github.com/mozilla/tts if result is better.
+ [ ] Wait for a free open source wavenet https://deepmind.com/blog/wavenet-generative-model-raw-audio/
+ [ ] test mimic2 https://github.com/MycroftAI/mimic2

# Current usage

For now, we directly call the `mimic` command with something like: `mimic -t <message> -voice slt_hts`

# Installation

Just follow instructions here: https://github.com/MycroftAI/mimic, it's pretty straight forward.