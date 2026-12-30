# PluginBase
A JUCE module containing building blocks for my JUCE based plugin projects

> **This project is discontinued and this repository will be archived.** It was only used by the
> [Schrammel OJD](https://github.com/JanosGit/Schrammel_OJD) plugin. The parts that are still needed there will move
> directly into that repository. There won't be any further development or bug fixes here.

## Known bugs
These bugs are present in the last version and won't be fixed in this repository. If you use this code, you might want to
apply the suggested fixes yourself.

### `MessageOfTheDay` might access freed memory
The detached thread started by `MessageOfTheDay::checkForNewMessages` captures `this`. If the object is deleted before the
server has answered, e.g. because the host deletes the plugin during a plugin scan, the thread reads freed memory.

*Suggested fix:* Capture copies of `url` and `currentPluginVersion` instead of `this`. Note that the thread could still be
running when the host unloads the plugin binary. Solving that needs a thread that is cancelled and joined.

### `MultichannelDelayLine` always delays by one sample
When the index drops below 0 in `push`, it's reset to 0 instead of `length - 1`. As it starts at 0, the delay is always one
sample, whatever the length. Because of that, the bypassed signal of a plugin based on `PluginAudioProcessorBase` isn't
aligned with the latency reported to the host if that is more than one sample.

*Suggested fix:* `if (idx < 0) idx = length - 1;`

### `MultichannelDelayLine::reset` doesn't clear the delay line
The samples are written through a cached pointer, so the `juce::AudioBuffer` still considers itself cleared and ignores the
call to `clear()`.

*Suggested fix:* Call `memory.setNotClear()` before `memory.clear()`.

### Wrong level after switching the bypass in blocks longer than 128 samples
The gain ramps in `PluginAudioProcessorBase::processWithBypassFade` only cover the first 128 samples of the block. The
signal that was faded out isn't silenced after that, so the rest of the block is the sum of the processed and the bypassed
signal, both at full level.

*Suggested fix:* Before adding both signals, clear the one that was faded out from `rampLength` to the end of the block.
That's `buffer` when fading into bypass and `bypassTempBuffer` when fading out of it.

### `PluginAudioProcessorBase::lastBlockWasBypassed` is never initialised
The first call to `processBlock` reads the flag before it was set, which is undefined behaviour. In practice, the first
block might get a bypass fade it shouldn't have.

*Suggested fix:* `bool lastBlockWasBypassed = false;`
