This wiki provides documentation for function: **fcn_geometry_find_slope_intercept_from_N_points**

It's also meant to be a simple "example" for students to follow for their own documentation.
***
# File header including input and output specifications:

The following is obtained by typing "help fcn_geometry_find_slope_intercept_from_N_points":

>   fcn_geometry_find_slope_intercept_from_N_points
>   Finds the slope and intercept of a line connecting two or more points
>   Format: 
>   [slope,intercept] = fcn_geometry_find_slope_intercept_from_N_points(points)
>  
>   INPUTS:
>        points: a Nx2 vector where N is the number of points, but at least 2. 
>  
>   OUTPUTS:
>        slope: a scalar (1x1) representing the slope connecting the two
>        points
>        intercept: a scalar (1x1) representing the y-axis intercept of the
>        line fit
>  
>   Examples:
>        
>        % BASIC example
>        points = [2 3; 4 5];
>        [slope,intercept] = fcn_geometry_find_slope_intercept_from_N_points(points)
>   
>   See the script: script_test_fcn_geometry_find_slope_intercept_from_N_points
>   for a full test suite.
>  
>   This function was written on 2020_06_25 by S. Brennan
>   Questions or comments? sbrennan@psu.edu


***
# Basic example
The basic usage is to pass in points in the format [X Y] where X and Y are columns. The column must be at least of length 2, representing the end-points of the line.

``` Matlab
%% Simplest example
points = [2 3; 4 5];
[slope,intercept] = fcn_geometry_find_slope_intercept_from_N_points(points);
fprintf(1,'Slope is: %.2f, Intercept is: %.2f\n',slope,intercept);
```
Which produces the expected result:

![Basic console result](https://github.com/ivsg-psu/PathPlanning_GeomTools_SlopeInterceptFromNPoints/blob/master/Figures/FIG_Basic_Example_Console_Output.jpg)

# Basic example with figure
If a figure number is passed as an argument, it produces a plot of the result with 100 equally-spaced points between the max and minimum x values.

``` Matlab
%% Example 1: a basic test
fig_num = 1;
points = [2 3; 4 5];
[slope,intercept] = fcn_geometry_find_slope_intercept_from_N_points(points,fig_num);
fprintf(1,'Slope is: %.2f, Intercept is: %.2f\n',slope,intercept);
```
Which produces the figure result:

<img src="https://github.com/ivsg-psu/PathPlanning_GeomTools_SlopeInterceptFromNPoints/blob/master/Figures/FIG_Basic_Example_Figure_Output.jpg" height="200" width="200" >

# Regression example
If more than two points are specified, the code performs a regression fit of the points


``` Matlab
%% Example 2: many points randomly determined
fig_num = 2;
slope = 3;
intercept = 4;
 
Npoints = 1000;
x_data = linspace(-2,5,Npoints)';
y_data = x_data*slope + intercept + intercept*0.2*randn(Npoints,1);
points = [x_data,y_data];
 
[slope,intercept] = fcn_geometry_find_slope_intercept_from_N_points(points,fig_num);
fprintf(1,'Slope is: %.2f, Intercept is: %.2f\n',slope,intercept);

```

Which produces the figure result:

![Example 2 of many points](https://github.com/ivsg-psu/PathPlanning_GeomTools_SlopeInterceptFromNPoints/blob/master/Figures/FIG_Example2_ManyPoints.jpg)

# Vertical Lines
Vertical lines produce a singularity, so these are handled via a special case in the code.

``` Matlab
%% Example 3: a vertical line
fig_num = 3;
points = [2 0; 2 2];
[slope,intercept] = fcn_geometry_find_slope_intercept_from_N_points(points,fig_num);
fprintf(1,'Slope is: %.2f, Intercept is: %.2f\n',slope,intercept); 
```

The resulting figure is also decimated inbetween the maximum and minimum y points, using 100 points

![Example 3 vertical line](https://github.com/ivsg-psu/PathPlanning_GeomTools_SlopeInterceptFromNPoints/blob/master/Figures/FIG_Example3_VerticalSegment.jpg)

# Code structure
The solution in the code is set up in matrix form.

The code sets up the problem as a regression form. Since the
equation of a line is:

    y = m*x + b

then:

    y1 = m*x1 + b

    y2 = m*x2 + b

    (etc)

or:

    Y = m*X+b

or:

    Y = [X 1]*[m b]';

Where X and Y are column vectors. This allows one to solve for [m b] via matrix multiplication via matrix algebra and pseudo-inversion:
 
    result = ([X 1]'*[X 1])\([X 1]*Y)
 
where the result variable contains the slope and intercept of the best-fit line through the points:

    result = [m b]. 
 
If the matrix is singular, e.g. if the x-coordinates are all the same,
the line is vertical and the slope is infinite, as is the intercept.
 
If the X matrix is 2x2, there's no need for the transpose. Each of these
conditions is handled separately in the code for speed.

# Other examples
Other examples can be found in script_test_fcn_geometry_find_slope_intercept_from_N_points.m

***
Written by S. Brennan on 2020_07_04. Contact him at sbrennan@psu.edu if you have questions.
