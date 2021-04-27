# DomainWarpedSampler
Defines a domain-warped noise function.
    
Inherits from [NoiseSeeded](./NoiseSeeded)    
    

## warp
* Type: [NoiseSeeded](./NoiseSeeded)    

Noise function used to warp input function.


## function
* Type: [NoiseSeeded](./NoiseSeeded)    

Input function (function to be warped)


## salt
* Default value: salt = 0    
* Type: [Integer](./Integer)    

Salt for both warp function and
input function.


## amplitude
* Default value: amplitude = 1    
* Type: [Double](./Double)    

Amplitude of warping. Values provided by
the warp function are multiplied by this constant.


