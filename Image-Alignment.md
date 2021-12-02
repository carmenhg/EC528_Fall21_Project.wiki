<H1> Image Alignment <H1>

## How satellite images are processed to obtain the desired coordinates in an area of land
These remotely sensed images are captured by satelites. Satelites have noise, which in this case means that the images doesn't exactly capture the grid we want to study. For this, the prototype must do an alignment process to prepare the correct image we want to process and have as input to the machine learning model. We know a few things about the images:

* The images were taken roughly two weeks apart.
* The tile we want has an area of 150 km^2.
* The tile we want has a resolution of 30 m^2, meaning each pixel has that area. 
* The coordinates of the top left corner 

With this information the prototype specifies a **nan** array that will serve as the main point for the images to align to it. 

<img src ="Images/Nan.png" style="height: 450px; width:500px;"/>

```python
time = xr.Variable('time', ['19700101']+index_time_from_filenames(filenames))
band = xr.Variable('band', index_from_filenames(filenames))
chunks = {'x':50000, 'y': 50000}
x = np.array([i*30 + 247530  for i in range( int((446010-247530)/30)  )]).astype('uint16')
y = np.array([i*30 + 4539000 for i in range( 6000)]).astype('uint16') #int((5027010-4539000)/30)
nan_data      = np.empty([1,x.shape[0],y.shape[0]]).astype('uint16')
nan_extent    = xr.DataArray(nan_data,dims=['band','x','y'],coords = [[1],x,y])
```

MAYBE ADD LINE NUMBERS ONCE CODE IS CLEANED

Now, talking through this snipet of code we have the major components for creating the nan array. 
Variables **x** and **y** represent the top left corner of the nan image. **nan_data** creates an empty numpy array, and **nan_extent** converts this from numpy to xarray. We need to convert this because the next function will align the images using xarray libraries. 
As for **chunks**, this is the chunk size for chunking the image. We have found that changing this parameter does not have any significant impact on the code performance. 

The prototype is using [Xarray](http://xarray.pydata.org/en/stable/), N-D labeled arrays and datasets in Python, to join the images to get the final image. 

```python
da = xr.concat([nan_extent]+[xr.open_rasterio(f, chunks=chunks) for f in filenames],join='left', dim=time).astype('uint16')
```

Xarray is using `open_rasterio` function to open the files first. One important thing to note is that the prototype is opening all the files before continuing. After the Xarray `concat` function joins together the open files with the nan_image using the `join='left'` choice. What this left alignemnt does is that it aligns all the items in a list (in this case the files) with the item at the beginning of the list (nan_extent).

Lastly, we have to get rid of the nan image

```python
da = da[1:,:,:,:] #now get rid of nan image
```

Using Xarray for the alignment imposed a memory blow up issue on the prototype. As the number of files being processed increased the additional memory induced in RAM grew exponentially. The files are relatively small because they are TIF files meaning this data is looseless compressed. When this memeory blow up happens, there is a lot extra added data that swamps the memory of the nodes. More information about this and possible solution in the page titled `Memory Blow Up`