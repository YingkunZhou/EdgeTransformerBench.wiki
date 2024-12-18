```python
import timm
params = [sum(p.numel() for p in timm.create_model(i).parameters())/1000000.0 for i in timm.list_models()]

n = [0 for i in range(10)]
for p in params:
    if p <= 5: n[0] += 1
    elif p <= 10: n[1] += 1
    elif p <= 15: n[2] += 1
    elif p <= 20: n[3] += 1
    elif p <= 25: n[4] += 1
    elif p <= 30: n[5] += 1
    elif p <= 35: n[6] += 1
    elif p <= 40: n[7] += 1
    elif p <= 45: n[8] += 1
    elif p <= 50: n[9] += 1
    
open('timm-1.0.12.log', 'a').write('\n'.join([str(p) for p in params]))
params = [i.strip() for i in open('timm-1.0.12.log', 'r').readlines()]
params = [float(p) for p in params]
```

- [timm-1.0.12.log](https://github.com/user-attachments/files/18185767/timm-1.0.12.log)
- [timm-0.9.12.log](https://github.com/user-attachments/files/18186184/timm-0.9.12.log)



