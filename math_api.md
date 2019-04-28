# [Math API](#math_api) [Dev]
Contain many mathematic functions such as sin(), acos(), pow(), etc.

## [Table of contents](#table-of-contents)
- [Convention](#convention)
- [Operation](#operation)
  - [pow()](#pow)
- [Trigonometry](#trigonometry)
  - [sin()](#sin)
  - [cos()](#cos)
  - [tan()](#tan)
  - [asin()](#asin)
  - [acos()](#acos)
  - [atan()](#atan)

## [Convention](#convention)
* When you see a string that start with "#" such as `#bb.math.foo` you can always assume that this is a scoreboard selector of objective `bb.variable`.  
So if I say `#bb.math.foo = 42` it'll translate to `/scoreboard players set #bb.math.foo bb.variable 42`
* `#bb.math.result` will **always** be where the result of math API be.

## [Operation](#operation)

### [pow()](#pow) 
Power function of an integer, i.e. `2^8`  
Function: `boomber:math/power`  
Input:  
`#bb.math.input.base`: base of the operation  
`#bb.math.input.power`: exponent of the operation  
Return: value of `base^power`
```
/scoreboard players set #bb.math.input.base bb.variable 2
/scoreboard players set #bb.math.input.power bb.variable 8
/function boomber:math/power

Return: #bb.math.result = 256
```

## [Trigonometry](#trigonometry)

### [sin()](#sin)
Sine function  
Function: `boomber:math/sin`    
Input: `#bb.math.input.angle`: an angle in degree  
Return: value of `sin(θ) * 1000`  
```
/scoreboard players set #bb.math.input.angle bb.variable 90
/function boomber:math/sin

Return: #bb.math.result = 1000
```

### [cos()](#cos)
Cosine function  
Function: `boomber:math/cos`    
Input: `#bb.math.input.angle`: an angle in degree  
Return: value of `cos(θ) * 1000`
```
/scoreboard players set #bb.math.input.angle bb.variable 90
/function boomber:math/cos

Return: #bb.math.result = 0
```

### [tan()](#tan)
Tangent function  
Function: `boomber:math/tan`    
Input: `#bb.math.input.angle`: an angle in degree  
Return: value of `tan(θ) * 1000`  
\* at angle 90 and 270 degrees will return 2147483648  
```
/scoreboard players set #bb.math.input.angle bb.variable 45
/function boomber:math/tan

Return: #bb.math.result = 1000
```

### [asin()](#asin)
Inverse sine function  
Functino: `boomber:math/asin`    
Input: `#bb.math.input.number`: integer in range [-1000, 1000]  
Return: value of `asin(number/1000)` in degrees (range [-90, 90])  
\* Anything beyond range [-1000, 1000] will return `#bb.math.result = 0`
```
/scoreboard players set #bb.math.input.number bb.variable 707
/function boomber:math/asin

Return: #bb.math.result = 45
```

### [acos()](#acos)
Inverse cosine function   
Function: `boomber:math/acos`    
Input: `#bb.math.input.number`: integer in range [-1000, 1000]  
Return: value of `asin(number/1000)` in degrees (range [0, 180])  
\* Anything beyond range [-1000, 1000] will return `#bb.math.result = 0`  
```
/scoreboard players set #bb.math.input.number bb.variable -1000
/function boomber:math/acos

Return: #bb.math.result = 180
```

### [atan()](#atan)
Inverse tangent function  
Function: `boomber:math/atan`  
Input: `#bb.math.input.number`: integer in range [-2147483648, 2147483648]  
Return: value of `atan(number/1000)` in degrees (range [-90, 90])  
```
/scoreboard players set #bb.math.input.number bb.variable 1000
/function boomber:math/atan

Return: #bb.math.result = 45
```