We held a micro-competition in which five participants contributed. Thanks to all participations of our Sumobot micro-competition, regardless of the results. The contributions mean a lot for us for further study. 

Note: All participants of micro-competition, user study, or experiments within this platform have given the their concern for us to record their gameplay data and use it for research purposes. 

We simulate the competition battles using the following details: 

## Experiment Configurations
```
timescale: 5
iteration: 10
timers: [60]s
actioninterval: [0.1, 0.2, 0.5]s
rounds: [bestof3]
skills: [boost, stone]
bots: [DAPPO_Cimin, FSM_Anandan, NN_Hasan, PPO_Lungky, PPO_Nunu, PPO (baseline), FSM (baseline), NN (baseline)]
- 8 bots 
- 56 bot matchups 
- configs per matchup 12
- 6720 total matches (each bot played 1680x2) 
```

## Results 

<html>
<body>
<!--StartFragment-->

Rank | Bot | Win-rate | Action Duration | Actions | Collisions
-- | -- | -- | -- | -- | --
1 | **DAPPO_Cimin** :crown: | **0.81 (0.27)** | 13.29 (17.98) | 117.98 (114.58) | 9.18 (5.64)
2 | NN | 0.77 (0.36) | 5.94 (5.65) | 76.5 (68.43) | 8.15 (4.03)
3 | FSM_Anandan | 0.7 (0.35) | 16.13 (19.87) | 224.11 (265.83) | 7.97 (5.61)
4 | PPO_Lungky | 0.56 (0.4) | 14.53 (17.52) | 113.09 (128.92) | 9.59 (6.69)
5 | NN_Hasan | 0.4 (0.42) | 26.78 (23.57) | 220.53 (163.54) | 9.38 (5.11)
6 | PPO | 0.35 (0.37) | 5.55 (7.43) | 23.23 (24.11) | 4.58 (4.06)
7 | FSM | 0.25 (0.35) | 6.85 (4.08) | 87.74 (72.49) | 3.73 (3.27)
8 | PPO_Nunu | 0.08 (0.14) | 3.86 (3.04) | 22.84 (16.1) | 2.9 (1.52)
<!--EndFragment-->
</body>
</html>

Highlight video: https://youtu.be/-HNPaIH-jzk 

Note: In the highlight video, we use `timescale 3` and `1 round`, and only `boost skill` for each match. 

### Win-rate Matrix
<p align="center">
<img width="700" alt="Win-rate Matrix" src="https://github.com/user-attachments/assets/3540443e-ea4e-4ebb-ae00-9471e4164081" />
</p>

### Bot Behavior
<p align="center">
<img width="500" alt="Bot Behavior" src="https://github.com/user-attachments/assets/db4fa3f1-b375-4def-aa22-84657148096f" />
</p>

### Mean Action
<p align="center">
<img width="500" alt="Mean Action" src="https://github.com/user-attachments/assets/d8a7e5d0-4058-4d7c-9929-830b4572ecc5" />
</p>

### Mean Collision 
<p align="center">
<img width="500" alt="Mean Collision" src="https://github.com/user-attachments/assets/a3b0e1fd-9522-49e8-beaf-f0e67ba058a8" />
</p>

### Mean Match Duration
<p align="center">
<img width="500" alt="Mean Match Duration" src="https://github.com/user-attachments/assets/3d0037f1-5729-4b54-a15c-f8f4b2829481" />
</p>

### Win-rate by Action Interval 
<p align="center">
<img width="500" alt="Win-rate by Action Interval" src="https://github.com/user-attachments/assets/ae8be8a5-8516-453b-8047-b083df319a21" />
</p>

### Win-rate by Skills
<p align="center">
<img width="500" alt="Win-rate by Skills" src="https://github.com/user-attachments/assets/8e1a5923-604c-4f61-ab79-f227af7aaf5e" />
</p>

### Action Distribution 
<p align="center">
<img width="500" alt="Action Distribution" src="https://github.com/user-attachments/assets/0955f223-bff0-4a44-9487-1a6c4ee91156" />
</p>

### Collision Distribution 
<p align="center">
<img width="500" alt="Collision Distribution" src="https://github.com/user-attachments/assets/74b2391a-d4c2-4a57-a7bc-6834c45427a5" />
</p>

### Action Over Time
<p align="center">
<img width="500" alt="Action Over Time" src="https://github.com/user-attachments/assets/bb7fc494-b12b-4b99-bf26-c08f5225ede4" />
</p>

<p align="center">
<img width="700" alt="Action Over Time" src="https://github.com/user-attachments/assets/a37575f6-7eb9-4abf-b82e-99b2c91601ed" />
</p>

### Win-rate - Action 
<p align="center">
<img width="700" alt="Win-rate - Action" src="https://github.com/user-attachments/assets/fce42a4e-a47c-4af6-ae63-73814c8bebda" />
</p>

### Heatmaps
DAPPO_Cimin 
<p align="center">
<img width="1024" alt="image" src="https://github.com/user-attachments/assets/ad7bca1e-b9de-4fea-9dce-4166e8042a60" />
</p>

NN 
<p align="center">
<img width="1024" alt="image" src="https://github.com/user-attachments/assets/3a87ef9b-1d2d-4a58-90b5-71ff5b268d9a" />
</p>

FSM_Anandan 
<p align="center">
<img width="1024" alt="image" src="https://github.com/user-attachments/assets/e960de6e-7367-4049-9551-17da08b2410d" />
</p>

PPO_Lungky
<p align="center">
<img width="1024" alt="image" src="https://github.com/user-attachments/assets/adc713f1-be85-4d4d-8b5d-068810756230" />
</p>

NN_Hasan
<p align="center">
<img width="1024" alt="image" src="https://github.com/user-attachments/assets/474f400f-010d-44ea-b17c-85de5ea1b16f" />
</p>

PPO
<p align="center">
<img width="1024" alt="image" src="https://github.com/user-attachments/assets/5ecc4394-7903-4aab-b4ad-a412770d3f7d" />
</p>

FSM
<p align="center">
<img width="1024" alt="image" src="https://github.com/user-attachments/assets/e87bd4c6-c229-49a0-b5ed-bb870ad34b58" />
</p>

PPO_Nunu
<p align="center">
<img width="1024" alt="image" src="https://github.com/user-attachments/assets/85deb2bb-0a29-41aa-95de-551b488a6a15" />
</p>