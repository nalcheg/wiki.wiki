Отображение байт в гигабайтах/мегабайтах/килобайтах
```bash
echo "83498543893452" | awk '{ sum=$1 ; hum[1024**3]="Gb";hum[1024**2]="Mb";hum[1024]="Kb"; for (x=1024**3; x>=1024; x/=1024){ if (sum>=x) { printf "%.2f %s\n",sum/x,hum[x];break } }}'
```
Суммирование колонки 5, в данном случае размер
```bash
ls -l | awk '{sum += $5} END {print sum}'
```

### Print columns
Print the all columns:
```bash
awk '{print $0}' FILE
```
Print the first column:
```bash
awk '{print $1}' FILE
```
Print the second column:
```bash
awk '{print $2}' FILE
```
Print the last column:
```bash
awk '{print $NF}' FILE
```
Print multiple columns (the first and the third columns):
```bash
awk '{print $1 $3}' FILE
```