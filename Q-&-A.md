# Your Questions, Answered.

<details>
<summary><b>Q: Why does SnapX's OCR feature require AVX instructions?</b></summary>

**A:** OCR involves heavy number-crunching to "read" text from images. AVX (Advanced Vector Extensions) are special instructions built into modern CPUs that let them do these calculations much, much faster. Without AVX, SnapX's OCR would be incredibly slow or just wouldn't work, as it relies on this hardware acceleration for its performance.

</details>

<details>
<summary><b>Q: Will this affect my computer, especially if it's older?</b></summary>

**A:** Most CPUs from around **2011 onwards** support AVX. This includes Intel's "Sandy Bridge" processors (Core i3/i5/i7 2xxx series) and AMD's "Bulldozer" processors. So, if your computer isn't extremely old, you likely have AVX. You can quickly check your CPU specs online or using system info tools if you're unsure.

</details>

<details>
<summary><b>Q: SnapX really started as a Linux project, didn't it? What's the plan to ensure Linux support remains first class?</b></summary>

**A:** You bet it did! SnapX's roots are 100% in the Linux community, and that hasn't changed. Every single decision I make for this project is with you, my fellow Linux users, in mind. That's why I made the firm choice to go **all-in on Avalonia UI**. Honestly, after putting a ton of time into it, Avalonia is simply the best path to reach my goals for this project. This meant `SnapX.GTK4` **was taken off my immediate roadmap about four months ago** so I could pour all my effort into the Avalonia UI.

</details>

<details>
<summary><b>Q: Avalonia applications run via X11 on Linux. Does this mean we're stuck with older tech or missing out on Wayland advancements?</b></summary>

**A:** Not at all, and it's a critical point. While Avalonia currently uses X11 as its display backend on Linux, it's very much a modern framework. Only a small section of Avalonia's functionality is non-functional under Xwayland. This is a huge win because it means you still get things like native file pickers, seamless screenshot integration, and other desktop features, even if the primary display protocol isn't Wayland yet.

And speaking of Wayland support, I'm keeping a very close eye on it. There's an [**active GitHub issue open on Avalonia's repository specifically tracking native Wayland support**](https://github.com/AvaloniaUI/Avalonia/issues/1243#issuecomment-3044659210). It's a massive effort for them, but the work is happening, and it means Wayland support could be coming from Avalonia itself in the **near future**. When that lands, SnapX will be ready to jump on board.

</details>

<details>
<summary><b>Q: Why does SnapX have a look that reminds me of Windows apps, kind of like WinUI?</b></summary>

**A:** Simple. Out of all the themes Avalonia offers, I found the WinUI-like design to be the cleanest and most visually appealing. So, purely and simply, I went with it because **I thought it looked elegant**. While SnapX is built for Linux users & macOS users, I chose this theme because it stood out among the options Avalonia's community provides.

</details>

<details>
<summary><b>Q: Is SnapX usable yet?</b></summary>

**A:** Nope, it should be once the v1.0.0 release comes out.

</details>