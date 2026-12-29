# IoT Intrusion Detection: MLP vs. 1D-CNN

Can a neural network spot attacks on IoT devices from network traffic alone, and does a convolutional model do it better than a simpler one? This project trains both on the RT-IoT2022 dataset and compares them across 12 traffic classes.

I built this for a graduate course project in the M.S. in Applied AI & IoT at Florida International University.

## Main results

Tested on 24,624 records the models had not seen.

| Model | Accuracy | Macro precision | Macro recall | Macro F1 | Parameters |
|---|---|---|---|---|---|
| MLP | 98.94% | 0.835 | 0.963 | 0.875 | 63,436 |
| 1D-CNN | 98.94% | 0.827 | 0.961 | 0.858 | 452,876 |

- **The simpler model was the better choice.** Both reached the same accuracy, but the 1D-CNN has about seven times as many parameters and took far longer to train.
- **Accuracy looks better than it is.** One attack, `DOS_SYN_Hping`, makes up 77% of the data, and both models classified it perfectly. On the other 11 classes, accuracy is about 95.4% for both.
- **Rare attacks are caught, but with false alarms.** Both models found all 7 `Metasploit_Brute_Force_SSH` test records, but most of their alerts for that class were wrong (precision 0.29 for the MLP and 0.12 for the 1D-CNN).

### F1-score by class

| Class | Test records | MLP | 1D-CNN |
|---|---|---|---|
| DOS_SYN_Hping | 18,932 | 1.000 | 1.000 |
| Thing_Speak | 1,622 | 0.946 | 0.951 |
| ARP_poisioning | 1,550 | 0.934 | 0.938 |
| MQTT_Publish | 829 | 0.996 | 0.995 |
| NMAP_UDP_SCAN | 518 | 0.968 | 0.960 |
| NMAP_XMAS_TREE_SCAN | 402 | 0.998 | 0.998 |
| NMAP_OS_DETECTION | 400 | 0.993 | 0.998 |
| NMAP_TCP_scan | 200 | 0.983 | 0.993 |
| DDOS_Slowloris | 107 | 0.851 | 0.876 |
| Wipro_bulb | 51 | 0.756 | 0.783 |
| Metasploit_Brute_Force_SSH | 7 | 0.452 | 0.212 |
| NMAP_FIN_SCAN | 6 | 0.625 | 0.588 |

![Training and validation curves](images/training_curves.png)

## How it works

1. Encode the protocol and service columns as numbers and standardize all 83 features.
2. Split the 123,117 records 80/20, keeping the class proportions the same in both parts.
3. Weight the classes so that mistakes on rare attacks cost more during training.
4. Train both models with the same optimizer, batch size, early stopping and learning-rate schedule.

## Limitations

- **Two classes have fewer than 10 test records**, so their scores could change a lot with a different split.
- **Port numbers are used as features.** The models may be learning which ports this testbed used, which would not carry over to another network.
- **The scaler was fitted before the split.** It should be fitted on the training data only.
- **Each model was trained once.** The small differences between them could change from run to run.

## Data

[RT-IoT2022](https://archive.ics.uci.edu/dataset/942/rt-iot2022), UCI Machine Learning Repository, https://doi.org/10.24432/C5P338, licensed under CC BY 4.0. The notebook downloads it automatically. Class names are spelled as they appear in the dataset.

## How to run it

```
pip install -r requirements.txt
jupyter notebook iot_intrusion_detection.ipynb
```

It also runs in Google Colab, where it was built. Scores may vary slightly between runs.

## Tools

Python, TensorFlow/Keras, scikit-learn, Pandas, Matplotlib, Seaborn

Built with AI assistance (Claude).

## Author

Juan-Carlos Diaz | [LinkedIn](https://linkedin.com/in/jcwonder)
