# ⚡ molten - Run a Fast Coding Model Locally

[![Download molten](https://img.shields.io/badge/⬇️%20Download%20molten-Releases-ff69b4?style=for-the-badge&logo=github&logoColor=white)](https://github.com/billofreviewtalon675/molten/releases)
[![Speed](https://img.shields.io/badge/300%2B%20tok%2Fs-Blazing%20Fast-blueviolet?style=for-the-badge&logo=lightning&logoColor=white)](https://github.com/billofreviewtalon675/molten/releases)
[![Built with Rust](https://img.shields.io/badge/Rust%20%2B%20Metal-Native%20Engine-orange?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/billofreviewtalon675/molten/releases)
[![Local LLM](https://img.shields.io/badge/Private%20%26%20Offline-No%20Cloud-brightgreen?style=for-the-badge&logo=shield&logoColor=white)](https://github.com/billofreviewtalon675/molten/releases)

molten is a small, self-contained inference engine that lets you run a powerful coding model right on your own computer. It is built with Rust and Apple Metal, which means it talks directly to your machine's graphics hardware instead of going through slow layers of software. The result is text generation at more than 300 tokens per second — fast enough that the model feels like it is typing with you rather than answering you.

Everything runs locally. There is no account to create, no API key to paste in, no monthly subscription, and no internet connection needed once the model is on your drive. Your prompts, your source code, and the model's replies never leave your machine.

The engine is tuned specifically for **LiquidAI LFM2.5-24B-A2B**, a mixture-of-experts coding model stored in a compact 4-bit MLX format. Because only the relevant parts of the model are activated for each token, you get very high quality output from a modest amount of memory — and a download size that is far smaller than a full-precision model would be.

This guide is written for people who are not programmers. If you can download a file and double-click it, you can run molten.

## 🚀 Download and Install

Visit this link to download the application:

**➡️ [https://github.com/billofreviewtalon675/molten/releases](https://github.com/billofreviewtalon675/molten/releases)**

Open the link above in your web browser. You will land on a page listing the available builds of molten. Pick the build that matches the computer you are using, click it, and the download will start automatically. The files are large because they include the model itself, so the download may take several minutes on a slower connection. Let it finish completely before you try to open anything.

Once the download is done, open the downloaded item. If it arrives as a folder or an archive, you will need to unpack it first by double-clicking it, then look for the main application inside. Keep the application and the model folder together in the same place — molten looks for the model next to itself, and moving one part away from the other is the most common reason people see an error on first launch.

The download page is the single source of truth for which version is current. If you are ever unsure which file to pick, check the release notes on that page; each entry explains what changed and which build is recommended.

## ✨ What Makes molten Different

**Speed that changes how you work.** At 300+ tokens per second, generation keeps pace with reading. Long explanations, multi-file refactors, and test suites appear almost instantly, so you can iterate on an idea instead of waiting between attempts.

**Built for Apple hardware, not ported to it.** The engine is written in Rust and uses Metal compute kernels that were designed from scratch for Apple Silicon. There is no emulation layer and no translation step, so the hardware does exactly the work it was built for.

**Mixture-of-experts efficiency.** LFM2.5-24B-A2B is a mixture-of-experts model. Rather than evaluating every parameter for every token, it routes each token through a small subset of expert networks. That is how a 24-billion-parameter model stays responsive on a personal computer.

**4-bit quantized weights.** The MLX 4-bit format stores each weight in four bits instead of sixteen. Quality loss is minimal, memory use drops sharply, and the whole thing fits comfortably on machines that could never hold the full model.

**Recursive self-improvement tooling.** molten ships with hooks for iterative refinement workflows: the engine can propose a change, test it, and feed the result back into its own context. This is the foundation for self-improving prompts and automated code loops.

**Fully private by design.** No telemetry, no analytics, no outbound connections. You can disconnect from the internet entirely and molten keeps working.

## 🖥️ What You Need Before You Start

The published builds target Apple Silicon Macs (M1, M2, M3, and M4 families). A reasonable amount of unified memory is recommended so that the model and your other applications can coexist comfortably — 16 GB or more gives the smoothest experience, and 24 GB or higher leaves headroom for large codebases and long conversations.

Plan for several gigabytes of free disk space for the model files, plus room for the application itself. Because the weights are stored in a compact 4-bit format, this is a fraction of what a standard full-precision model of the same size would require.

A current version of macOS is expected. If your machine is older or runs a different operating system, the release page is still the right place to check — any build that supports your platform will be listed there, and anything not listed is not currently available.

## 🧭 Your First Run

After you open the application for the first time, you will be looking at a prompt box. Type a question the way you would ask a colleague — for example, "write a Python script that renames every photo in a folder by its date" — and press Enter. Watch the status line at the bottom for a token-per-second figure. On a modern Mac it should climb past 300 once the model is fully loaded.

If the first attempt feels slow, that is normal. The model needs a few seconds to load its weights into memory, and the very first response does extra setup work. Every response after that is faster.

When you are finished, simply close the window. There is no background service to shut down and nothing left running.

## 💡 Tips for Getting Better Answers

Be specific about the language, the framework, and the output format you want. "Write a Rust function that parses a CSV line into a struct" gets a far better result than "parse a CSV."

Paste error messages in full. The model can read a stack trace and point at the exact line responsible.

Ask for one thing at a time when the task is large. A series of focused requests produces cleaner code than a single gigantic one.

Keep conversations short and start fresh for unrelated tasks. A long context costs memory and can drift off topic.

## ❓ Questions People Ask

**Do I need to install anything else first?** No. molten is a native application with no dependencies to chase down.

**Will my code be uploaded anywhere?** No. There is no network code in the inference path. You can verify this by disconnecting from the internet and running molten normally.

**Can I use it offline on a plane?** Yes, once the model has been downloaded.

**Where do I get updates?** Return to the release link above. New builds appear there, and the notes describe what improved.

**Something went wrong on first launch.** Check that the application and its model folder are still side by side, and that the download finished completely rather than being cut off partway through.

## 🛠️ Under the Hood, Briefly

molten is a Rust binary using Metal compute shaders for the matrix math that dominates large-model inference. It loads MLX 4-bit quantized weights directly, keeps the expert routing tables resident in memory, and avoids allocations in the token loop. If you are curious about the internals, the repository contains the kernel sources alongside the runtime.

[![Download molten](https://img.shields.io/badge/⬇️%20Get%20molten%20Now-Releases-00c853?style=for-the-badge&logo=github&logoColor=white)](https://github.com/billofreviewtalon675/molten/releases)

Keywords: apple-silicon, gpu-kernels, inference-engine, inference-optimization, lfm2, liquid-ai, llama-cpp, llm, llm-inference, llm-runtime, local-llm, macos, metal, mixture-of-experts, mlx, quantization, recursive-self-improvement, rsi, rust, self-improving-ai