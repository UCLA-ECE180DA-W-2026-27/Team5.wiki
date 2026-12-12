# Why Is Sensor Data Noisy, and How Can We Filter It?

*Bingyao Li — Team 5*

## 1. Introduction

Imagine a stationary robot measuring a nearby obstacle. Its distance sensor reports 19.8, 20.3, 19.6, and 20.5 cm even though nothing moves. Reacting to every fluctuation could make the robot repeatedly stop and restart. However, smoothing too aggressively could delay its response when an obstacle actually approaches.

Sensors convert physical quantities into electrical or digital measurements, which contain uncertainty and unwanted variations called **noise**. Filtering helps produce more stable measurements, but it also changes how quickly a system detects real events. This article explains common noise sources, how three practical filters work, and how to choose between them. One shared distance example demonstrates both spike rejection and the response to a sudden obstacle.

## 2. Why Is Sensor Data Noisy?

A useful starting model is

$$
x[n] = s[n] + v[n],
$$

where $x[n]$ is the measurement at sample $n$, $s[n]$ is the desired signal, and $v[n]$ is unwanted noise. This model simplifies reality: sensors can also have fixed offsets, nonlinear errors, and invalid readings.

**Electronic noise** includes thermal noise caused by random charge-carrier motion [1]. An analog-to-digital converter (ADC) also rounds continuous inputs to discrete levels, introducing quantization error [2]. Moving averages can reduce small fluctuations when successive errors are sufficiently uncorrelated. However, quantization error is not always random, and averaging cannot reliably remove a fixed offset; calibration addresses that problem.

**Environmental interference** may come from motors, switching supplies, or optical reflections. Isolated erroneous readings suit a median filter. Repetitive electrical interference requires checking its frequency and reducing the disturbance at its source: grounding, wiring, and power-supply improvements may matter more than smoothing.

**Mechanical vibration** affects an inertial measurement unit (IMU), which measures acceleration and angular velocity. A moving average or exponential moving average can suppress rapid vibrations when the desired motion changes more slowly. However, vibration can also be useful physical information. If desired motion and interference occupy the same frequency range, simple smoothing cannot reliably separate them. Filter selection therefore depends on the unwanted pattern and the task, not only on which component produced it.

## 3. Common Methods for Filtering Sensor Data

### 3.1 Moving Average Filter

A causal moving average uses the current measurement and $N-1$ previous measurements:

$$
y[n] = \frac{1}{N}\sum_{k=0}^{N-1}x[n-k].
$$

It is **causal** because it needs no future samples. Positive and negative random errors partly cancel. For zero-mean, uncorrelated errors with equal variance $\sigma^2$, the output-noise variance is

$$
\mathrm{Var}(y_{\mathrm{noise}}) = \frac{N\sigma^2}{N^2} = \frac{\sigma^2}{N}.
$$

Thus, noise standard deviation falls to $\sigma/\sqrt{N}$; averaging four samples halves it under these assumptions [3]. Positively correlated errors generally provide less benefit, and a constant measurement bias remains.

The moving average is a **low-pass filter**: it preserves slowly varying components while attenuating many rapid variations. Rapid oscillations tend to cancel within a window, while slowly changing values reinforce each other. Its frequency rejection is uneven, so it is not a precise way to isolate arbitrary interference.

Smoothing also blends old and new signal values. At sampling frequency $f_s$, its group delay is [4]

$$
\tau_g = \frac{N-1}{2f_s}.
$$

For $N=5$ and $f_s=10\ \mathrm{Hz}$, this is $0.2\ \mathrm{s}$. For this linear-phase filter, group delay describes its signal delay; an obstacle threshold can be crossed at a different time, as Section 5 demonstrates. A running sum makes each update inexpensive, although the filter still stores a window of samples.

### 3.2 Exponential Moving Average Filter

An exponential moving average (EMA) combines the latest measurement with the previous output:

$$
y[n] = \alpha x[n] + (1-\alpha)y[n-1], \qquad 0 < \alpha \leq 1.
$$

Repeated substitution shows that older samples receive weights $\alpha$, $\alpha(1-\alpha)$, $\alpha(1-\alpha)^2$, and so on, apart from the decaying initialization term. This exponentially decreasing memory makes the EMA a first-order low-pass filter requiring only one stored output [5].

A larger $\alpha$ responds faster but smooths less. A smaller value suppresses rapid fluctuations more strongly and takes longer to settle. For example, with $\alpha=0.2$, a new reading of 24 cm and previous output of 20 cm produce

$$
y[n] = 0.2(24) + 0.8(20) = 20.8\ \mathrm{cm}.
$$

For a constant new input, the remaining error is multiplied by $1-\alpha$ each update. Its exponential time constant is therefore

$$
\tau = -\frac{1}{f_s\ln(1-\alpha)}, \qquad 0<\alpha<1.
$$

At 10 Hz and $\alpha=0.2$, $\tau\approx0.45\ \mathrm{s}$: after roughly this time, about 37% of the initial step error remains. This is a settling measure, not a fixed detection delay. At $\alpha=1$, the output simply equals the measurement.

### 3.3 Median Filter

A median filter sorts an odd-sized window and selects its middle value [6]. Consider the five readings used at the spike in Section 4:

$$
[20.0,\ 20.3,\ 19.8,\ 20.1,\ 85.0]\ \mathrm{cm}.
$$

Their mean is 33.04 cm, but their median is 20.1 cm. The median depends on rank rather than the magnitude of an extreme value, so one isolated spike cannot dominate a five-sample window.

However, a real short event may also disappear if it occupies too few samples [4]. For a clean two-level step, the output changes once the new level occupies a majority of the window. Unlike the moving average and EMA, the median is nonlinear; it does not have their conventional linear-filter frequency response or a universal group delay. Small windows are practical, but sorting generally costs more than an EMA update.

## 4. Comparing the Filters on the Same Data

Table 1 summarizes how each method connects to a measurement problem.

**Table 1. Practical filter choices and their limitations.**

| Filter | Useful situation | Main compromise |
|---|---|---|
| Moving average | Small, approximately uncorrelated fluctuations; a fixed averaging window is convenient | Stores recent samples; spreads a spike across the window and blends real transitions |
| EMA | Continuous microcontroller monitoring with limited memory | One state value; spike effects decay gradually, and tuning depends on sampling rate |
| Median | Occasional isolated outliers among otherwise consistent readings | Resists extreme magnitudes; can suppress genuine brief events and requires a majority to follow a step |

For a direct comparison, use 45 synthetic samples at 10 Hz. The true distance is 20 cm until sample 25, then drops to 10 cm. Before the step, deliberately constructed small fluctuations surround 20 cm; sample 10 is an 85 cm error. These are illustrative data, not hardware measurements or a statistical noise experiment.

With indices starting at 0, the first 25 measurements, in centimeters, are: 20.1, 19.8, 20.4, 19.9, 20.2, 19.7, 20.0, 20.3, 19.8, 20.1, 85.0, 19.9, 20.0, 19.8, 20.3, 19.7, 20.1, 20.2, 19.9, 20.0, 20.2, 19.8, 20.1, 19.9, 20.0. The remaining 20 measurements are all 10.0 cm.

All filters process exactly this sequence. Both windowed filters use the latest five samples, and the EMA uses $\alpha=0.2$. Initialize pre-record samples to 20 cm and the EMA state to 20 cm. Figure 1 and Table 2 show the resulting outputs.

![Sensor filter comparison](https://github.com/user-attachments/assets/a7acb2dd-09aa-476d-b28a-7fd22fe6c9f8)


**Fig. 1.** Three views of one synthetic record, sampled at 10 Hz: (a) stationary fluctuations, (b) the 85 cm outlier at 1.0 s, and (c) the true distance decrease at 2.5 s. All filters are causal; the moving average and median use $N=5$, and the EMA uses $\alpha=0.2$. Outputs are held until the next sample. The dashed horizontal line in (c) is an illustrative 12 cm decision threshold. The panels use different vertical scales. Figure and data were generated for this article.

**Table 2. Selected samples from the same record. Distances are in centimeters, rounded to two decimal places.**

| Sample $n$ | Time (s) | Raw | Moving average | EMA | Median |
|---:|---:|---:|---:|---:|---:|
| 9 | 0.9 | 20.10 | 19.98 | 20.02 | 20.00 |
| 10 | 1.0 | 85.00 | 33.04 | 33.02 | 20.10 |
| 14 | 1.4 | 20.30 | 33.00 | 25.35 | 20.00 |
| 24 | 2.4 | 20.00 | 20.00 | 20.57 | 20.00 |
| 25 | 2.5 | 10.00 | 17.96 | 18.45 | 19.90 |
| 27 | 2.7 | 10.00 | 13.98 | 15.41 | 10.00 |
| 28 | 2.8 | 10.00 | 12.00 | 14.33 | 10.00 |
| 32 | 3.2 | 10.00 | 10.00 | 11.77 | 10.00 |

The spike raises the moving average for five outputs, while the EMA retains a decaying contribution. The median stays near 20 cm. At the real step, that same majority rule makes the median wait for three close readings. These settings illustrate different behaviors; they are not tuned for equal noise reduction and do not establish a universal ranking.

## 5. The Trade-Off Between Noise Reduction and Response Time

Suppose a demonstration controller flags an obstacle when its input is $\leq12\ \mathrm{cm}$. In Fig. 1(c), the raw input crosses at sample 25, the median at 27, the moving average at 28, and the EMA at 32. Relative to the first changed measurement, their additional delays are 0, 0.2, 0.3, and 0.7 s, respectively. These times exclude sensor acquisition, computation, and actuation.

The moving average's 0.3 s threshold delay differs from its 0.2 s group delay because threshold crossing depends on the step size and decision threshold. The EMA's time constant likewise does not equal its threshold delay.

Sampling rate matters: the same five-sample moving average has a 0.02 s group delay at 100 Hz, compared with 0.2 s at 10 Hz. Choose parameters from the acceptable response time, then test noise rejection. A smooth trace alone does not demonstrate a suitable obstacle detector.

## 6. Practical Example: Filtering Distance Measurements on a Robot

A robot with a time-of-flight (ToF) distance sensor could apply the following Arduino-style EMA after validating each reading:

```cpp
const float alpha = 0.2f;
float filteredDistance = 0.0f;
bool initialized = false;

void updateDistance(float newDistance) {
    if (!initialized) {
        filteredDistance = newDistance;
        initialized = true;
    } else {
        filteredDistance +=
            alpha * (newDistance - filteredDistance);
    }
}
```

This original example initializes from the first valid reading; the simulation instead starts at the known 20 cm baseline. With approximately constant sampling intervals, both implement the same recurrence. Reject nonfinite values and sensor-reported failures before updating, and track how long the last valid measurement has been held. A stale output must not silently appear current.

Log timestamps, raw readings, and filtered outputs together, then test stationary operation, isolated errors, and sustained distance changes on the actual robot. Figure 1 shows why the EMA cannot remove a large spike immediately. A median followed by an EMA is another option, but their combined response must be measured. Brief close-obstacle readings also need evaluation before choosing a rejection rule.

## 7. Conclusion

Moving averages reduce uncorrelated fluctuations through cancellation, EMAs provide adjustable smoothing with little memory, and medians reject isolated extremes through ranking. Each mechanism can also suppress or delay useful information. Match the filter to the observed error pattern, sampling rate, and required response, and compare raw and filtered measurements during real changes as well as stationary tests.

## References

[1] Analog Devices, “Managing Noise in the Signal Chain, Part 1: Annoying Semiconductor Noise, Preventable or Inescapable?,” Aug. 7, 2014. [Online]. Available: https://www.analog.com/en/resources/technical-articles/managing-noise-in-the-signal-chain-part-1-annoying-semiconductor-noise-preventable-or-inescapable.html

[2] Analog Devices, “Managing Noise in the Signal Chain, Part 2: Noise and Distortion in Data Converters,” Aug. 7, 2014. [Online]. Available: https://www.analog.com/en/resources/technical-articles/2022/07/16/11/45/managing-noise-in-the-signal-chain-part-2-noise-and-distortion-in-data-converters.html

[3] S. W. Smith, “Noise Reduction vs. Step Response,” in *The Scientist and Engineer's Guide to Digital Signal Processing*, ch. 15. California Technical Publishing, 1997. [Online]. Available: https://www.dspguide.com/ch15/2.htm

[4] MathWorks, “Signal Smoothing,” *Signal Processing Toolbox Documentation*. [Online]. Available: https://www.mathworks.com/help/signal/ug/signal-smoothing.html. [Accessed: Dec. 11, 2026].

[5] S. W. Smith, “Single Pole Recursive Filters,” in *The Scientist and Engineer's Guide to Digital Signal Processing*, ch. 19. California Technical Publishing, 1997. [Online]. Available: https://www.dspguide.com/ch19/2.htm

[6] SciPy Community, “Signal Processing,” *SciPy User Guide*, sec. “Median Filter.” [Online]. Available: https://docs.scipy.org/doc/scipy/tutorial/signal.html#median-filter. [Accessed: Dec. 11, 2026].
