# Example Directory

## Bar chart
<p align="left">
  <img src="https://github.com/SunnerLi/Hurry/blob/master/Img/hurry_icon.png" height=128 width=128/>
</p>
```python
x = ['Buring\nxiancao', 
     'Hot\norange\ntea', 
     'Hot\nred\nbean\nsoup',  
     'Coffee\nsmoothies', 
     'Cold\nmilk\ntea']
y = [280, 200, 320, 120, 180]

if __name__ == "__main__":
    plt = BarhChart(x, y, ["Cups"])
    plt.show()
```