# Example Directory
The following shows each type of the chart. You can check which type you want to use. The code is given at below.    
<br/>
<br/>
## Bar Chart
<p align="left">
  <img src="https://github.com/SunnerLi/chart/blob/master/img/barChart3.jpg"/>
</p>
```python
x = ['ROC', 'Japan', 'English', 'America', 'Singapore', 'Korea', 'Philippines']
y = [[72, 77, 74, 74, 75, 70, 66], [78, 80, 80, 79, 79, 77, 69]]

if __name__ == "__main__":
    plt = BarChart(x, y, ["Male", "Female"])
    plt.show()
```
<br/>
## Bar Horizontal Chart
<p align="left">
  <img src="https://github.com/SunnerLi/chart/blob/master/img/barChart1.jpg"/>
</p>
```python
x = ['Buring\nxiancao', 'Hot\norange\ntea', 'Hot\nred\nbean\nsoup', 'Coffee\nsmoothies', 'Cold\nmilk\ntea']
y = [280, 200, 320, 120, 180]

if __name__ == "__main__":
    plt = BarhChart(x, y, ["Cups"])
    plt.show()
```