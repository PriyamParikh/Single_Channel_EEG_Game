# NeuroGlide | Single-Channel EEG Game

Guide a balloon through a field of moving stars. Each star you catch adds one point. A Random Forest classifier controls the balloon using a single signal channel from a **BioAmp EXG Pill** and an **Arduino Uno R3**. You can also play back a recording without connecting any hardware.

| Smoothed model score | Predicted state | Balloon movement |
|---|---|---|
| Above 10% | Attention (`AT`) | Rises ↑ |
| 10% or below | Relax (`RL`) | Descends ↓ |

The 10% threshold is a game setting. The score estimates how closely a signal window matches the training examples labelled `AT`. It cannot tell you how attentive someone is.

## Try the demo without hardware

Use Python 3.11 or later. Download or clone `Single_Channel_EEG_Game`, then open a terminal in the folder containing [app.py](app.py) and [requirements.txt](requirements.txt). On Windows, run the following commands. On macOS or Linux, replace `py` with `python3`.

```powershell
py -m pip install -r requirements.txt
py app.py --demo
```

1. Open [http://127.0.0.1:5000](http://127.0.0.1:5000) and keep the terminal open. The HTML game needs the local Flask server.
2. Wait about two seconds for the first prediction, then click **Start game**. The demo replays the recorded samples and ignores the recorded labels during play.
3. If **Waiting for valid signal** appears, check the signal diagnostics. The sample recording contains substantial clipping. For a demonstration only, tick **Allow exploratory gameplay during poor signal quality** to see the balloon move despite the warning.

Use **Reset** to clear the score. Press `Ctrl+C` in the terminal to stop the server.

## Connect a live sensor

> **Electrical safety** — Follow the [manufacturer’s BioAmp EXG Pill guide](https://docs.upsidedownlabs.tech/hardware/bioamp/bioamp-exg-pill/index.html) for EEG electrode placement and precautions. While electrodes are attached, run the laptop on battery with its charger disconnected. Keep the setup isolated from mains-powered equipment. This is an educational prototype.

For the standard 5 V BioAmp EXG Pill, connect the board pins as shown below.

| BioAmp EXG Pill | Arduino Uno R3 |
|---|---|
| VCC | 5V |
| GND | GND |
| OUT | A0 |

1. Upload [BioAmp_FocusRelax.ino](arduino/BioAmp_FocusRelax/BioAmp_FocusRelax.ino) using the Arduino IDE. The sketch sends one 10-bit reading per line at 115200 baud, targeting 256 samples per second.
2. Close the Arduino Serial Monitor and Serial Plotter. Stop the demo if it is running, then run `py app.py`.
3. Open the same local address, click **Refresh ports**, select the Arduino port and click **Connect**.
4. Check that the waveform updates and the signal passes the basic checks. Click **Start game**.

If the port is busy, close any other application using it. If the web address is busy, run `py app.py --web-port 5001` and open [http://127.0.0.1:5001](http://127.0.0.1:5001).

## How the signal controls the game

The [Python server](app.py) analyses the latest 512 samples and updates the prediction every 256 samples. At 256 Hz, that gives a two-second window with a one-second step. The [feature extractor](bci_ml.py) calculates time-domain statistics, spectral power and autocorrelation. The classifier uses 120 trees. The live score gives 65% weight to the previous smoothed score and 35% to the latest prediction.

The [browser dashboard](templates/index.html) shows the latest four seconds of raw readings and relative power in the delta, theta, alpha, beta and gamma bands. Movement pauses by default when more than 10% of a window hits the ADC limits (0 or 1023) or the signal is nearly flat. This quality check is separate from the game threshold.

## Reproduce the recorded-data results

The demo uses the bundled [trained model](model/focus_relax.joblib). To retrain it without overwriting the original, run the [training script](train_model.py) with a separate output folder.

```powershell
py train_model.py --output runs/retrained/focus_relax.joblib
py app.py --demo --model runs/retrained/focus_relax.joblib
```

The script reads `data/training.csv` and `data/testing.csv`. Each file needs a `Value` column with readings from 0 to 1023 and a `Class` column containing `AT` or `RL`. The script uses non-overlapping windows and discards incomplete windows at label changes. It writes `evaluation.json` beside the new model.

| Recorded data | Training | Testing |
|---|---:|---:|
| Raw samples | 1,308,608 | 305,999 |
| Complete windows | 2,555 | 596 |
| Samples at ADC limits | 58.19% | 62.01% |

At the 10% game threshold, the model classified **500 of 596 test windows correctly (83.89%)**. The [evaluation report](model/evaluation.json) gives the following counts before live smoothing.

| Recorded label | Predicted Relax | Predicted Attention |
|---|---:|---:|
| Relax | 236 | 62 |
| Attention | 34 | 264 |

**What this result means.** Each recording contains just one continuous block per class. The files lack timestamps and participant or session identifiers, so the analysis assumes 256 Hz. Clipping and interference may help the classifier distinguish recording conditions. The result describes these recordings only. Performance with new people, new sessions and live gameplay remains unverified.
