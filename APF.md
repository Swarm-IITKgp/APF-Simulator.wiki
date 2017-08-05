APF is based on an object moving under the effect of potential fields. The potential field exerts a force on the bot which allows the bot to move. The net field acting on the bot is the summation of attractive field of destination point and repulsive field of the obstacles.
The path is computed using gradient descent algorithm which moves the bot in the direction of decreasing field.

Main challenge with this approach is the problem of local minima.

### OUR APPROACH:

>**1. Use of gaussian function for source , obstacles and destination**

###### GAUSSIAN FUNCTION:


● The idea is to generate peaks at the location of obstacles and sink at the goal by making use of the gaussian function. The gradient of which can be used such that the peaks serves a repulsive potential field near the obstacle which let the bot to move away from it. And the sink would serve as a attractive potential field at the goal which makes the bot to move towards the goal.


● Consider a circular Gaussian Function, having a bivariate normal distribution and equal standard deviation i.e. 

![equation](http://www.sciweavers.org/tex2img.php?eq=%20%5Calpha%20%3D%20%20%20%5Calpha%20_%7Bx%7D%20%2B%20%5Calpha%20_%7By%7D%20&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)


![equation](http://www.sciweavers.org/tex2img.php?eq=%20f%28x%29%20%3D%201%2F2%20%20%5CPi%20%20%20%20%5Csigma%20%5E%7B2%7D%20e%5E%7B-%5B%20%28x-%20%20%5Cmu%20_%7Bx%7D%20%20%29%5E%7B2%7D%20%2B%20%20%28y-%20%20%5Cmu%20_%7By%7D%20%20%29%5E%7B2%7D%20%5D%2F2%20%20%5Csigma%20%5E%7B2%7D%20%7D%20%20&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)



● Let x1 , y1 be the coordinates of a point where source , obstacle or goal is located. To generate a gaussian surface considering any of the above as its centre, use the

Following in the above gaussian function:

1. Exponent= 

![equation](http://www.sciweavers.org/tex2img.php?eq=%5B%20%28x-%20x_%7B1%7D%20%29%5E%7B2%7D%20%2B%20%28y-%20y_%7B1%7D%20%29%5E%7B2%7D%20%5D%2F2%20%20%5Csigma%20%5E%7B2%7D%20&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)

2. Amplitude = 

![equation](http://www.sciweavers.org/tex2img.php?eq=1%2F%20%5Csigma%202%20%5Csqrt%7B2%20%5CPi%20%20%7D%20&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)

And for the sink amplitude will be the negative of the above.


● Following are some test cases performed using the above function:

### TEST CASES:


● In the cases below , the image at the left depict the path of the bot , and the right one shows the map of the potential field generated using the gaussian function
● The green point represents the destination point in the left image
● Consider a map of size 500 x 500

**Case 1**:

| POINT    | LOCATION | SIGMA VALUE |
|----------|----------|-------------|
| Obstacle | 200, 200 | 30          |
| Initial  | 55, 62   | 100         |
| Final    | 400, 350 | 100         |

![1](images/1.jpg)

**Case 2**:

| POINT    | LOCATION | SIGMA VALUE |
|----------|----------|-------------|
| Obstacle | 200, 200 | 50          |
| Initial  | 55, 62   | 100         |
| Final    | 400, 350 | 100         |

![2](images/2.jpg)

**Observation** : As sigma value of obstacle is increased, the path takes a bigger round near obstacle and then stops due to the absence of potential Gradient nearby

**Case 3**: When obstacle is near to the initial point

![3](images/3.jpg)

**Observation**:

1. The gaussian peak surface of source and obstacle merges with each other as they are close.
2. As by the map, the lower gradient is at the back side of source , the bot moves away from the destination
3. To reach the destination sigma of the destination point must be sufficiently larger.

| POINT    | LOCATION | SIGMA VALUE |
|----------|----------|-------------|
| Obstacle | 200, 200 | 30          |
| Initial  | 150, 150 | 80          |
| Final    | 400, 350 | 100         |

>**2. Use of parabolic function for the goal instead of gaussian function**


● In search of better results , we switched to a parabolic attractive field function from the gaussian function for the goal point as given below:
            
![equation](http://www.sciweavers.org/tex2img.php?eq=D%20%3D%20%20%5Csqrt%7B%20%28x-%20x_%7B1%7D%20%29%5E%7B2%7D%20%20%2B%20%28y-%20y_%7B1%7D%20%29%5E%7B2%7D%7D%20%0A%0Af%28x%29%20%3D%5Cbegin%7Bcases%7D%5Ceta%20%28tD%20-%200.5%20t%5E%7B2%7D%20%29%20%26%20D%3Et%5C%5C%20%5Ceta%20%280.5%20D%5E%7B2%7D%20%29%20%26%20D%3Ct%5Cend%7Bcases%7D%20&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)


 ● Here the net potential field is the sum of the gaussian function for obstacles and source and the parabolic function for goal

##### TEST CASES:

**Case 1**:

| POINT    | LOCATION | SIGMA VALUE |
|----------|----------|-------------|
| Obstacle | 200, 200 | 30          |
| Initial  | 55, 62   | 50          |
| Final    | 400, 350 | 150         |

![4](images/4.jpg)

**Case 2**: When obstacle is near to the source

| POINT    | LOCATION | SIGMA VALUE |
|----------|----------|-------------|
| Obstacle | 200, 200 | 30          |
| Initial  | 150, 150 | 50          |
| Final    | 400, 350 | 150         |

![5](images/5.jpg)

**Observation**: Here, when the gaussian function for the goal is changed to the parabolic one,bot successfully gets a path towards the goal, unlike the gaussian function case


**Case 3**:

| POINT      | LOCATION | SIGMA VALUE |
|------------|----------|-------------|
| Obstacle 1 | 200, 50  | 30          |
| Obstacle 2 | 200, 200 | 30          |
| Obstacle 3 | 50, 200  | 30          |
| Initial    | 150, 150 | 50          |
| Final      | 400, 350 | 150         |

![6](images/6.jpg)
**Observation**: Bot stops in between

**Case 4**: On decreasing sigma of the obstacle in the above case

| POINT      | LOCATION | SIGMA VALUE |
|------------|----------|-------------|
| Obstacle 1 | 200, 50  | 20          |
| Obstacle 2 | 200, 200 | 20          |
| Obstacle 3 | 50, 200  | 20          |
| Initial    | 150, 150 | 50          |
| Final      | 400, 350 | 150         |

![7](images/7.jpg)
**Observation** : This time it works, bot gets a path to reach the goal


 >**3. Use of plateau function for the obstacles instead of gaussian** :

Following function is used for the obstacle repulsive potential instead of the gaussian:

        ![equation](http://www.sciweavers.org/tex2img.php?eq=f%28x%29%20%3D%5Cbegin%7Bcases%7D%20%5Ceta%20min%28%20%281-1%2Fc%29%5E%7B2%7D%20%2C%20threshold%29%20%26%20c%3C%20%5Calpha%20%5C%5C%200%20%26%20c%3E%20%5Calpha%20%5Cend%7Bcases%7D%20%0A%0Awhere%2C%20c%20%3D%20%20%5Csqrt%7B%20%28x-%20x_%7B1%7D%20%29%5E%7B2%7D%2F%20a%5E%7B2%7D%20%2B%20%28y-%20y_%7B1%7D%20%29%5E%7B2%7D%2F%20b%5E%7B2%7D%20%20%7D%20%0A%0A&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)
        and 
![equation](http://www.sciweavers.org/tex2img.php?eq=%20%5Calpha%20%2C%20%20%5Ceta%20&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0) , threshold are some arbitrary constants


##### TEST CASES:

**Case 1**:

| POINT      | LOCATION | SIGMA VALUE |
|------------|----------|-------------|
| Obstacle 1 | 250, 250 | 20          |
| Initial    | 250, 50  | 30          |
| Final      | 250, 450 | 150         |

**Observation**: Bot not moves from the initial point as the gradient along the rectangular axes is same


**Case 2**:  Same case as above, but now instead of checking the gradient only along the rectangular axes , it is checked in all possible radial directions

![8](images/8.jpg)

>**4. Remove any repulsive potential field for the source**:

As we have considered a parabolic function for the goal point the bot automatically moves away from the source.

>**5. Ignore consideration of sigma for any point**

>**6. Use of a filter waypoint function to make the path smooth :**

The code first find the appropriate path then this filter waypoint function ,by the use of a list , takes the consecutive three points successively. And check the gradient at the mid-point of the first and third point, if it is less than the gradient of the second point, the second point is changed by the mid point. In this way, the function iteratively check for the points until the path becomes smooth.

##### TEST CASES:

Consider a = 100 ,b = 50

**Case 1**: One obstacle

| POINT      | LOCATION |
|------------|----------|
| Obstacle 1 | 200, 200 |
| Initial    | 55, 62   |
| Final      | 400, 350 |

![9](images/9.jpg)

**Case 2**: Two obstacles

| POINT      | LOCATION |
|------------|----------|
| Obstacle 1 | 200, 150 |
| Obstacle 2 | 300, 300 |
| Initial    | 55, 62   |
| Final      | 400, 350 |

![10](images/10.jpg)

**Case 3**:

| POINT      | LOCATION |
|------------|----------|
| Obstacle 1 | 200, 100 |
| Obstacle 2 | 100, 200 |
| Initial    | 55, 62   |
| Final      | 400, 350 |

![11](images/11.jpg)

**Case 4**: Three obstacles

| POINT      | LOCATION |
|------------|----------|
| Obstacle 1 | 200, 300 |
| Obstacle 2 | 300, 300 |
| Obstacle 3 | 300, 200 |
| Initial    | 250, 250 |
| Final      | 300, 400 |

![12](images/12.jpg)

**Observation**: Failed to find a path, when the goal is present at the back of the obstacle

**Case 5**:

| POINT      | LOCATION |
|------------|----------|
| Obstacle 1 | 150, 300 |
| Obstacle 2 | 150, 150 |
| Obstacle 3 | 350, 225 |
| Initial    | 250, 50  |
| Final      | 250, 450 |

![13](images/13.jpg)

