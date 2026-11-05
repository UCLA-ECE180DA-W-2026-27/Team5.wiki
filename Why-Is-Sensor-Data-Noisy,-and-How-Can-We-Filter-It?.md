# Why Is Sensor Data Noisy, and How Can We Filter It?

## 1. Introduction

Imagine building a robot that uses a distance sensor to detect nearby obstacles. Even when the robot and the obstacle remain completely still, the sensor might report distances of 19.8 cm, 20.3 cm, 19.6 cm, and 20.5 cm. If the robot reacts to every small change, it may repeatedly stop and move, even though nothing around it has changed.

This is a common problem in robotics and embedded systems. Sensors convert physical quantities, such as distance, temperature, acceleration, and sound, into electrical or digital signals. However, these measurements are rarely perfect. Random fluctuations and unwanted interference can make the measured values different from the actual physical quantities.

These unwanted variations are generally referred to as **noise**. Excessive noise can reduce measurement accuracy and cause unstable behavior in systems that depend on sensor readings.

Fortunately, engineers can use signal processing techniques to reduce noise and make sensor measurements more reliable. This article explains where sensor noise comes from, introduces three common filtering methods, and discusses how to choose an appropriate filter for real-time robotic applications.

## 2. Why Is Sensor Data Noisy?

A simplified mathematical model of a noisy sensor measurement is:

\[
x[n] = s[n] + v[n]
\]

where:

- \(x[n]\) is the measured sensor value at sample \(n\).
- \(s[n]\) is the actual signal we want to measure.
- \(v[n]\) is the unwanted noise added to the measurement.

This additive model is useful for understanding many noise problems, although real sensors may also experience bias, nonlinear errors, and other effects.

Sensor noise can come from several different sources.

### 2.1 Electronic Noise

Electronic components naturally generate noise. One example is *thermal noise*, which results from the random motion of charge carriers inside conductors and electronic devices.

Another example is quantization error. When an analog-to-digital converter (ADC) converts a continuous voltage into a digital number, it must round the input to one of a limited number of discrete values. This introduces a small difference between the original voltage and the digital representation.

These effects exist even when the sensor is operating correctly.

### 2.2 Environmental Interference

The surrounding environment can also affect sensor measurements.

For example, electromagnetic interference from motors, switching power supplies, or nearby electrical equipment may introduce unwanted fluctuations. In a robot, servo motors can create electrical disturbances that affect other components sharing the same power supply.

Environmental conditions can also cause measurement errors. Optical distance sensors may be affected by reflections, surface properties, or strong ambient light.

### 2.3 Mechanical Vibrations

Motion and vibration are particularly important in robotics.

An inertial measurement unit (IMU) measures acceleration and angular velocity. When a robot walks, its motors and mechanical structure may vibrate, introducing high-frequency components into the sensor readings.

Some of these components represent real physical motion, while others may not be relevant to the task. For example, a robot trying to estimate its overall orientation may not need to respond to every small vibration from a moving leg.

Therefore, filtering is not simply about removing all changes in a signal. The goal is to preserve useful information while reducing unwanted variations.

## 3. Common Methods for Filtering Sensor Data

Different filters are designed for different types of noise. Three commonly used approaches are moving average filters, exponential moving average filters, and median filters.

### 3.1 Moving Average Filter

A moving average filter replaces the current measurement with the average of several recent measurements.

For a window containing \(N\) samples, the filter is defined as:

$$
y[n] = \frac{1}{N}\sum_{k=0}^{N-1}x[n-k]
$$

where \(y[n]\) is the filtered output and \(N\) is the number of samples used.

For example, suppose a distance sensor returns the following measurements:

| Sample | Distance (cm) |
|---|---:|
| 1 | 20.1 |
| 2 | 19.8 |
| 3 | 20.4 |
| 4 | 19.9 |
| 5 | 20.2 |

The average is:

$$
y=\frac{20.1+19.8+20.4+19.9+20.2}{5}
=20.08\text{ cm}
$$

Instead of using one potentially inaccurate measurement, the system uses the average of five readings.

**Advantages:** Moving average filters are simple to implement, require little computation, and work well for reducing small, approximately zero-mean random fluctuations.

**Limitations:** Larger averaging windows create smoother results but also introduce delay. If an obstacle suddenly appears, the filtered distance may take several samples to reflect the change.

### 3.2 Exponential Moving Average Filter

An exponential moving average (EMA) filter is another popular choice for embedded systems.

Unlike a simple moving average, which stores or processes multiple previous samples, an EMA filter updates its output using only the latest measurement and the previous filtered value:

$$
y[n]=\alpha x[n]+(1-\alpha)y[n-1]
$$

where \(0<\alpha\leq1\) controls how strongly the filter responds to new measurements.

A larger value of \(\alpha\) gives more weight to the newest measurement, producing a faster response but less smoothing. A smaller value produces smoother output but reacts more slowly to changes.

For example, if the previous filtered distance is 20 cm, the new measurement is 24 cm, and \(\alpha=0.2\), then:

$$
y[n]=0.2(24)+0.8(20)=20.8\text{ cm}
$$

Instead of immediately jumping from 20 cm to 24 cm, the filtered measurement increases gradually.

**Advantages:** The EMA filter requires very little memory and is easy to implement on microcontrollers such as the ESP32.

**Limitations:** Like other low-pass filters, it can delay the detection of sudden changes. The parameter \(\alpha\) must be selected based on the sensor's sampling rate and the required system response time.

### 3.3 Median Filter

A median filter is especially useful when sensor data occasionally contains large, isolated errors, sometimes called *outliers* or *spikes*.

Instead of averaging measurements, the median filter sorts a group of samples and selects the middle value.

Consider these distance measurements:

$$
[20.1,\ 20.2,\ 85.0,\ 19.9,\ 20.0]
$$

Most readings are close to 20 cm, but one measurement is 85 cm.

The average is:

$$
\frac{20.1+20.2+85.0+19.9+20.0}{5}
=33.04\text{ cm}
$$

This result is far from the typical measurements.

However, sorting the values gives:

$$
[19.9,\ 20.0,\ 20.1,\ 20.2,\ 85.0]
$$

The median is 20.1 cm, which is much more representative of the surrounding readings.

**Advantages:** Median filters are effective at rejecting isolated spikes without allowing their magnitude to dominate the output.

**Limitations:** A median filter may remove short but legitimate events, and larger windows can introduce delay. It is also not necessarily the best choice for continuous, small-amplitude random noise.

## 4. Comparing Filtering Methods

The best filtering method depends on the characteristics of the noise and the requirements of the application.

| Filter | Main strength | Main limitation | Typical application |
|---|---|---|---|
| Moving Average | Simple reduction of random fluctuations | Introduces delay | Temperature and slowly varying measurements |
| Exponential Moving Average | Low memory usage and adjustable smoothing | Can respond slowly to sudden changes | Continuous microcontroller sensor monitoring |
| Median | Rejects isolated spikes | Can remove brief real events | Distance sensors with occasional invalid readings |

Figure 1 compares simulated noisy distance measurements with two filtering approaches.
<img width="1750" height="1050" alt="sensor_noise_filter_comparison" src="https://github.com/user-attachments/assets/c7eaa9d1-4923-4dc5-82d0-0ac0b1a005b8" />

*Fig. 1. Illustrative simulation of a distance signal containing random noise and occasional spikes. A moving average reduces small fluctuations, while a median filter helps reject isolated outliers. The two examples use different window configurations, so the figure demonstrates their behavior rather than a controlled performance ranking.*

The figure highlights an important principle: **no single filter is best for every sensor or application**. Filter selection must consider both the type of unwanted noise and the information the system needs to preserve.

## 5. The Trade-Off Between Noise Reduction and Response Time

Filtering can improve the stability of sensor measurements, but stronger filtering does not always produce a better system.

A filter that averages more samples generally produces a smoother signal. However, it may also delay the detection of important events.

Suppose a robot uses a distance sensor to avoid falling off a table. If the robot approaches an edge, the distance measurement may change suddenly. An excessively slow filter could delay the response until the robot is already too close to the edge.

This creates a trade-off between two engineering goals:

- **Noise reduction:** Preventing random measurement variations from causing unnecessary actions.
- **Responsiveness:** Detecting meaningful changes quickly enough for the system to react safely.

Another important factor is the sensor's sampling frequency. A sensor that provides 100 measurements per second can collect ten samples in 0.1 seconds. A sensor that provides only ten measurements per second requires one full second to collect the same number.

Therefore, the same filter window can behave very differently depending on the sampling rate.

For safety-critical decisions, engineers should also consider how to handle invalid readings, sensor failures, and sudden hazards rather than relying only on heavily smoothed measurements.

## 6. Practical Example: Filtering Distance Measurements on a Robot

Consider a small autonomous robot equipped with a time-of-flight (ToF) distance sensor.

The sensor continuously measures the distance to nearby objects. However, reflections, changes in surface properties, and measurement uncertainty may occasionally produce unstable readings.

One possible solution is to use an exponential moving average to smooth the measurements before they are passed to the robot's behavior-control system.

A simple Arduino-style implementation is:

```cpp
float alpha = 0.2;
float filteredDistance = 0.0;
bool initialized = false;

void updateDistance(float newDistance) {
    if (!initialized) {
        filteredDistance = newDistance;
        initialized = true;
    } else {
        filteredDistance =
            alpha * newDistance +
            (1.0 - alpha) * filteredDistance;
    }
}
```

This function assumes that `newDistance` is a valid measurement and that the sensor is sampled at a reasonably consistent interval.

The first measurement initializes the filter. Each subsequent measurement updates the previous output.

The filtered result can then be used by the robot's navigation or behavior logic. For example, a robot could slow down when the measured distance approaches an obstacle threshold.

However, this basic implementation should not be treated as a complete safety system. Invalid measurements must be checked, and sudden dangerous conditions may require immediate action instead of waiting for the filtered signal to respond.

A more complete implementation could also apply a median filter to remove occasional spikes before using an EMA for smoother continuous measurements.

When testing the filter, engineers should compare the raw and filtered signals under both stationary and moving conditions. They should also measure how quickly the system responds when an obstacle suddenly appears.

## 7. Conclusion

Sensor noise is an unavoidable part of real-world electronic and robotic systems. It can originate from electronic components, environmental interference, mechanical vibrations, and measurement limitations.

Signal processing provides several practical ways to reduce these unwanted variations. Moving average filters are simple and effective for small random fluctuations. Exponential moving average filters offer adjustable smoothing with low memory requirements. Median filters are particularly useful for rejecting occasional extreme measurements.

However, filtering introduces an important engineering trade-off. A smoother signal may be easier to interpret, but excessive filtering can hide meaningful changes or delay the system's response.

For robotic systems, the objective is not to make sensor readings look perfectly smooth. It is to produce measurements that are reliable enough for decision-making while preserving the speed and information necessary for safe operation.

## References

[1] Analog Devices, "Managing Noise in the Signal Chain, Part 1: Annoying Semiconductor Noise, Preventable or Inescapable?" 2014. https://www.analog.com/en/resources/technical-articles/managing-noise-in-the-signal-chain-part-1-annoying-semiconductor-noise-preventable-or-inescapable.html

[2] Analog Devices, "Managing Noise in the Signal Chain, Part 2: Noise and Distortion in Data Converters," 2014. https://www.analog.com/en/resources/technical-articles/2022/07/16/11/45/managing-noise-in-the-signal-chain-part-2-noise-and-distortion-in-data-converters.html

[3] SciPy, "Signal Processing Tutorial," *SciPy Documentation*. https://docs.scipy.org/doc/scipy/tutorial/signal.html

[4] IEEE Robotics and Automation Society, "Sensors and Sensing," *RAS University*. https://www.ieee-ras.org/ras-university/?ras_page=docs%2Fchap2_sensing%2Fsensors-and-sensing

[5] National Instruments, "NI-9252 Filtering," *NI-9252 Getting Started*. https://www.ni.com/docs/en-US/bundle/ni-9252-getting-started/page/overview.html