# Example Directory
The following shows each type of the chart. You can check which type you want to use. The code is given at below.    

## Bar chart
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