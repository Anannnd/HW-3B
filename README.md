n = len(data)
moving_avg = []

for i in range(n):
    start = i - radius
    if start < 0:
        start = 0
    
   end = i + radius
    if end > n - 1:
        end = n - 1

   window = data[start:end+1]
    avg = sum(window) / len(window)
    moving_avg.append(avg)

    
