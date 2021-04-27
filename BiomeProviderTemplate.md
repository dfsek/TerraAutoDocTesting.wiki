# BiomeProviderTemplate
Configures a biome provider.
    
Children:
* [ImageProviderTemplate](./ImageProviderTemplate)
* [SingleBiomeProviderTemplate](./SingleBiomeProviderTemplate)
* [BiomePipelineTemplate](./BiomePipelineTemplate)
    


## resolution
* Default value: resolution = 1    
* Type: [Integer](./Integer)    

Resolution of this provider.
A resolution of 1 means that 1 block = 1 sample.


## blend.noise
* Default value: blend = new NoiseSeeded() {

    @Override
    public NoiseSampler apply(Long seed) {
        return new ConstantSampler(0);
    }

    @Override
    public int getDimensions() {
        return 2;
    }
}    
* Type: [NoiseSeeded](./NoiseSeeded)    

Noise function to use for blending biomes at edges.


## blend.amplitude
* Default value: blendAmp = 0d    
* Type: [Double](./Double)    

Amplitude of edge blending, in blocks.


