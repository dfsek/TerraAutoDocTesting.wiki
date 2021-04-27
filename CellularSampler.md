# CellularSampler
Inherits from [NoiseFunction](./NoiseFunction)    
    

## distance
* Default value: cellularDistanceFunction = CellularSampler.DistanceFunction.EuclideanSq    
* Type: [CellularSampler](./CellularSampler)\<[DistanceFunction](./DistanceFunction)\>    



## return
* Default value: cellularReturnType = CellularSampler.ReturnType.Distance    
* Type: [CellularSampler](./CellularSampler)\<[ReturnType](./ReturnType)\>    



## jitter
* Default value: cellularJitter = 1.0D    
* Type: [Double](./Double)    



## lookup
* Default value: lookup = new NoiseSeeded() {

    @Override
    public NoiseSampler apply(Long seed) {
        return new OpenSimplex2Sampler((int) (long) seed);
    }

    @Override
    public int getDimensions() {
        return 2;
    }
}    
* Type: [NoiseSeeded](./NoiseSeeded)    



