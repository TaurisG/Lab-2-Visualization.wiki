# Goal
This lab aims to learn how to import data into Python and use it to create plots. We also learned how to use visualization functions which will become more important later in the semester.

# Overview
In this lab, we used Matplotlib for example plots and images and the code we need to create them. Throughout the lab, we frequently use wget to download and np.loadtxt to read the datasets. We learn how to create Polar plots, display images, fit straight lines to data sets, create multipanel plots, and 3D projections.



## Reading in and Plotting Data
Using wget, we can download datasets from anywhere online using a URL, with np.loadtxt, we can read the data and use it in Python
```python
!wget http://www-personal.umich.edu/~mejn/cp/data/stars.txt
!ls

star_data = np.loadtxt('stars.txt')
temp = star_data[:,0]
mag = star_data[:,1]

plt.figure(figsize=(7,6))

plt.plot(temp,mag,'b*',alpha=.2)
plt.xlim(0,13000)
plt.ylim(-5,20)

ax = plt.gca()
ax.invert_xaxis()
ax.invert_yaxis()

plt.xlabel("Magnitude")
plt.ylabel("Temperature")

plt.text(10000,10,"White Dwarfs")
plt.text(5000,0,"Giants")
```


## Polar Plots
Polar plots are circular plots that can be especially useful with data relating to the unit circle, degrees, or radians.
```python
r = np.linspace(0,2,200)
theta = 2*r*(np.pi)

fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
ax.plot(theta, r)
ax.set_rmax(2)
ax.set_rticks([0.5, 1, 1.5, 2])  # Less radial ticks
ax.set_rlabel_position(-22.5)  # Move radial labels away from plotted line
ax.grid(True)

ax.set_title("A line plot on a polar axis", va='bottom')
plt.show()
```


## Image Display
With the wget function, we can take URLs from existing websites and import the images using the plt.imshow and image.imread commands.
```python
!wget https://cdn.britannica.com/55/117255-050-B945DCA5/Cathedral-Siena-Italy.jpg

secondimage = image.imread("Cathedral-Siena-Italy.jpg")
plt.imshow(secondimage)
```


## Fitting a Straight Line to Data
After reading the millikan.txt data file we can use the data to create a line of best fit using the polyval and polyfit functions.
```python
!wget http://www-personal.umich.edu/~mejn/cp/data/millikan.txt
!ls

S = np.loadtxt('millikan.txt')
x = S[:,0]
y = S[:,1]

c = np.polyfit(x,y,1)
xline = np.linspace(x[0],x[-1],100)
yline = np.polyval(c,xline)

plt.figure()
plt.plot(xline,yline,'ro')
```


## Histogram
Histograms are useful for demonstrating the distribution of values. Here we learn how to add vertical lines to plots, in this case, using it to show the average of the data.
```python
plt.figure(figsize=(8,6))

gauss_values = np.random.normal(size=100)
plt.hist(gauss_values)
print("average value = {:.2f}".format(np.mean(gauss_values)))
print("the STD = {:.2f}".format(np.std(gauss_values)))

plt.axvline(x = np.average(gauss_values),c='k',linestyle = '--',zorder=1000)
```

## Multipanel Plot
In situations where multiple plots are required, using multi-panel plots is recommended. Multi-panel plots can have any number of rows and columns full of plots with separate arrays of data, saving space and keeping relevant graphs together.
```python
t = np.linspace(0,2*np.pi,100)

a = np.sin(t)
b = np.cos(t)
c = np.tan(t)

plt.figure(figsize = (8,6))
plt.subplot(2,2,1)
plt.plot(t,a,'ro',markersize = 2)
plt.title('Sine')

plt.subplot(2,2,2)
plt.plot(t,b,'bo',markersize = 2)
plt.title('Cosine')

plt.subplot(2,2,3)
plt.plot(t,c,'go',markersize = 2)
plt.plot('Tangent')

plt.subplot(2,2,4)
plt.plot(t,a,'ro',markersize = 2)
plt.plot(t,b,'bo',markersize = 2)
plt.plot(t,c,'go',markersize = 2)
```


## 3D Plots
3D plots are useful when a third variable might be present, time, in this case.
```python
fig = plt.figure()

ax = plt.axes(projection = '3d')
time = np.linspace(0,10)
x = np.cos(time)
y = np.sin(time)
plt.plot(x,y,time)

plt.title('3D Projection')
```