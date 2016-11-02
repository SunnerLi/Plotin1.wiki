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
## Bar Stack Chart
<p align="left">
  <img src="https://github.com/SunnerLi/chart/blob/master/img/barChart2.jpg"/>
</p>
```python
x = [87, 88, 89, 90, 91]
y = [[1877, 1115, 1832, 1842, 731], [3860, 1772, 3368, 3229, 1781]]
labels = ['Second half year', 'First half year']

if __name__ == "__main__":
    plt = BarStackChart(x, y, labels)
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
<br/>
## Bar Horizontal Stack Chart
<p align="left">
  <img src="https://github.com/SunnerLi/chart/blob/master/img/barChart8.jpg"/>
</p>
```python
x = ['The 6th selection area', 'The 5th selection area', 'The 4th selection area',
        'The 3rd selection area', 'The 2nd selection area', 'The 1st selection area']
y = [[5, 2, 2, 2, 2, 4], [6, 5, 5, 7, 5, 6]]

if __name__ == "__main__":
    plt = BarhStackChart(x, y, ["Male", "Female"])
    plt.show()
```
<br/>