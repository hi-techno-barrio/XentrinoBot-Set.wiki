
Mathematical Relations for  Mobile **XentrinoBot**

Discussion on inverse \and forward kinematics equations and the parameters

1)2WD differential using common wheels 

2) 3WD two differential wheels + one wheel (caster wheel) all using common wheels 

3) 4WD using common wheels 

4) 3WD using omni wheels position or configured in a triangular shape apart

5) 4WD omni wheels positioned or configured in a diamond or rectangle shape apart

6) 4WD mecanum wheels 


2WD differential using common wheels:
Forward Kinematics:

vx = (r/2) * (wL + wR)
w = (r/L) * (wR - wL)
where vx is the x-component of the linear velocity of the robot, w is the angular velocity of the robot, wL and wR are the angular velocities of the left and right wheels, r is the radius of the wheels, and L is the distance between the wheels.

Inverse Kinematics:

wL = (1/r) * (vx - L*w/2)
wR = (1/r) * (vx + L*w/2)
where vx is the desired x-component of the linear velocity of the robot, w is the desired angular velocity of the robot, wL and wR are the required angular velocities of the left and right wheels, r is the radius of the wheels, and L is the distance between the wheels.
3WD two differential wheels + one wheel (caster wheel) all using common wheels:
Forward Kinematics:

vx = (r/3) * (2wL + 2wR - wC)
vy = 0
w = (r/(3L)) * (wL - wR)
where vx is the x-component of the linear velocity of the robot, vy is the y-component of the linear velocity of the robot, w is the angular velocity of the robot, wL and wR are the angular velocities of the two differential wheels, wC is the angular velocity of the caster wheel, r is the radius of the wheels, and L is the distance between the two differential wheels.
Inverse Kinematics:

wL = (2vx + Lw)/(2*r)
wR = (2vx - Lw)/(2*r)
wC = -vy/L
where vx is the desired x-component of the linear velocity of the robot, vy is the desired y-component of the linear velocity of the robot, w is the desired angular velocity of the robot, wL and wR are the required angular velocities of the two differential wheels, wC is the required angular velocity of the caster wheel, r is the radius of the wheels, and L is the distance between the two differential wheels.

**4WD using common wheels:**
Forward Kinematics:

vx = (r/4) * (w1 + w2 + w3 + w4)
vy = 0
w = (r/(4L)) * (-w1 + w2 - w3 + w4)
where vx is the x-component of the linear velocity of the robot, vy is the y-component of the linear velocity of the robot, w is the angular velocity of the robot, w1, w2, w3, and w4 are the angular velocities of the four wheels, r is the radius of the wheels, and L is the distance between the front and rear wheels.
Inverse Kinematics:

w1 = (1/r) * (vx - vy - L*w)
w2 = (1/r) * (vx + vy + L*w)
w3 = (1/r) * (vx - vy + L*w)
w4 = (1/r) * (vx + vy - L*w)
where vx is the desired x-component of the linear velocity of the robot,vy is the desired y-component of the linear velocity of the robot, w is the desired angular velocity of the robot, w1, w2, w3, and w4 are the required angular velocities of the four wheels, r is the radius of the wheels, and L is the distance between the front and rear wheels.

3WD using omni wheels positioned or configured in a triangular shape:
Forward Kinematics:

vx = (r/3) * (w1 + w2 + w3)
vy = (r/3) * (sqrt(3)*w3 - sqrt(3)*w2)
w = (r/(3*sqrt(3)*L)) * (w1 + w2 + w3)
where vx is the x-component of the linear velocity of the robot, vy is the y-component of the linear velocity of the robot, w is the angular velocity of the robot, w1, w2, and w3 are the angular velocities of the three omni wheels, r is the radius of the wheels, and L is the distance between the wheels.
Inverse Kinematics:

w1 = (1/r) * (vx - (1/2)vy - Lw)
w2 = (1/r) * (vx + (1/2)vy - Lw)
w3 = (1/r) * (-vy - L*w)
where vx is the desired x-component of the linear velocity of the robot, vy is the desired y-component of the linear velocity of the robot, w is the desired angular velocity of the robot, w1, w2, and w3 are the required angular velocities of the three omni wheels, r is the radius of the wheels, and L is the distance between the wheels.
4WD omni wheels positioned or configured in a diamond or rectangle shape:
Forward Kinematics:

vx = (r/4) * (w1 + w2 + w3 + w4)
vy = (r/4) * (-w1 + w2 + w3 - w4)
w = (r/(4L)) * (w1 - w2 + w3 - w4)
where vx is the x-component of the linear velocity of the robot, vy is the y-component of the linear velocity of the robot, w is the angular velocity of the robot, w1, w2, w3, and w4 are the angular velocities of the four omni wheels, r is the radius of the wheels, and L is the distance between the front and rear wheels.
Inverse Kinematics:

w1 = (1/r) * (vx - vy - L*w)
w2 = (1/r) * (vx + vy + L*w)
w3 = (1/r) * (vx - vy + L*w)
w4 = (1/r) * (vx + vy - L*w)
where vx is the desired x-component of the linear velocity of the robot, vy is the desired y-component of the linear velocity of the robot, w is the desired angular velocity of the robot, w1, w2, w3, and w4 are the required angular velocities of the four omni wheels, r is the radius of the wheels, and L is the distance between the front and rear wheels.
4WD mecanum wheels:
Forward Kinematics:
vx = (r/4) * (w1 + w2 + w3 + w4)
vy = (r/4) * (-w1 + w2 - w2 - w3 + w4)

w = (r/(4L)) * (w1 - w2 - w3 + w4)
where vx is the x-component of the linear velocity of the robot, vy is the y-component of the linear velocity of the robot, w is the angular velocity of the robot, w1, w2, w3, and w4 are the angular velocities of the four mecanum wheels, r is the radius of the wheels, and L is the distance between the front and rear wheels.

Inverse Kinematics:

w1 = (1/r) * (vx - vy - L*w)
w2 = (1/r) * (vx + vy + L*w)
w3 = (1/r) * (vx - vy + L*w)
w4 = (1/r) * (vx + vy - L*w)
where vx is the desired x-component of the linear velocity of the robot, vy is the desired y-component of the linear velocity of the robot, w is the desired angular velocity of the robot, w1, w2, w3, and w4 are the required angular velocities of the four mecanum wheels, r is the radius of the wheels, and L is the distance between the front and rear wheels.
Note that these equations are only applicable to ideal conditions and do not take into account factors such as wheel slip, motor inefficiencies, and external disturbances. In practice, additional calibration and compensation techniques may be necessary to ensure accurate and reliable motion control of the mobile robot.

