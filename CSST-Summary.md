This is a brief summary of CSST based on CSST White Paper v1.2, which will introduce CSST major parameters, instruments, major topics, and so on. 

# System Design
  - ## Major Optics System 
    - ### [Optical Paths](https://github.com/CSSTsci/GalaxyAGN_science_discussion/blob/main/CSST%20Summary/optics.png)
    - ### Technical Indexs:   
      - Clear aperture of major mirror (主镜通光口径): 2 m   
      - Focal length (焦距): 28 m   
      - Field of view (视场): >1.7 deg^2  
      - Spatial resolution (R<sub>80</sub>): ~0.13''  
      - [More details](https://github.com/CSSTsci/GalaxyAGN_science_discussion/blob/main/CSST%20Summary/%E6%A8%A1%E5%9D%97%E4%B8%BB%E8%A6%81%E6%8A%80%E6%9C%AF%E6%8C%87%E6%A0%87.pdf)

  - ## Backend Modules
    - ### [Modules Arrangement](https://github.com/CSSTsci/GalaxyAGN_science_discussion/blob/main/CSST%20Summary/module.png)
    - ### Modules Introduction:    
      1. #### Multi-color photometry and slitless spectroscopy survey module (多色成像和无缝光谱巡天模块)      
          - Main focal plane: 60%(7bands, 18 filters): NUV, u, g, r, i, z, y   
          &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&ensp;  40%(3bands, 12 gratings): GU, GV, GI  
          - Multi-color photoemtry system
            - Band information

| band | wavelength range ($\mu$m)| efficiency (>) |limiting magnitude| LM of deep field |
| :-:  | :-:                      | :-:            | :-:              | :-:              | 
| NUV  | 0.255-0.32               | 0.26           |  25.4            |   26.7           |
| u    | 320-400              | 0.26           |  25.4            |   26.7           |
| NUV  | 255-320              | 0.26           |  25.4            |   26.7           |
| NUV  | 255-320              | 0.26           |  25.4            |   26.7           |
| NUV  | 255-320              | 0.26           |  25.4            |   26.7           |
| NUV  | 255-320              | 0.26           |  25.4            |   26.7           |

d            <table>
        <tr>
            <th>band</th> <th>wavelength range (nm)</th> <th>efficiency (>)</th> <th>limiting magnitude</th> <th>LM of deep field</th>
        </tr>
        <tr>
            <th>NUV</th> <th>255-320</th> <th>0.26</th> <th>25.4</th> <th>26.7</th>
        </tr>
        <tr>
            <th>u</th> <th>320-400</th> <th>0.32</th> <th>25.4</th> <th>26.7</th>
        </tr>
        <tr>
            <th>g</th> <th>400-550</th> <th>0.58</th> <th>26.3</th> <th>27.5</th>
        </tr>
        <tr>
            <th>r</th> <th>550-690</th> <th>0.63</th> <th>26.0</th> <th>27.2</th>        
        </tr>
        <tr>
            <th>i</th> <th>690-820</th> <th>0.62</th> <th>25.9</th> <th>27.0</th>
        </tr>
        <tr>
            <th>z</th> <th>820-1000</th> <th>0.25</th> <th>25.2</th> <th>26.4</th>
        </tr>
        <tr>
            <th>y</th> <th></th> <th></th> <th>24.4</th> <th>25.7</th>
        </tr>
            </table>


      - [Filter Arrangement](https://github.com/CSSTsci/GalaxyAGN_science_discussion/blob/main/CSST%20Summary/filter.png)  
    - Slitless spectroscopy system          
      - Band information
          <table>
        <tr>
            <th>band</th> <th>wavelength range (nm)</th> <th>efficiency (>)</th> <th>resolution R</th> <th>LM(mean/accumulated)</th> 
            <th>LM of deep field (mean/accumulated)</th>
        </tr>
        <tr>
            <th>GU</th> <th>255-410</th> <th>0.5</th> <th>287</th> <th>20.5/23.1</th> <th>21.8/24.1</th> 
        </tr>
        <tr>
            <th>GV</th> <th>400-640</th> <th>0.55</th> <th>232</th> <th>21.0/23.4</th> <th>22.2/24.6</th> 
        </tr>
        <tr>
            <th>GI</th> <th>620-1000</th> <th>0.55</th> <th>207</th> <th>21.0/23.5(600-900) &emsp;&emsp;&emsp;&emsp;&emsp;&emsp; 20.3/-(900-970)</th>   <th>22.1/24.6(600-900) &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;21.4/-(900-970)</th>
        </tr>
          </table>
          mean:各个波长分辨单元平均 &emsp;&emsp;accumulated:波段区间累积星等   

    2. #### Multi-channel imaging system (多通道成像仪) 

    3. #### Integral Field Spectrograph (积分视场光谱仪) 
      * Field of view (市场面积): 6 arcsec * 6 arcsec   
      * Spatial resolution: 0.2 arcsec  
      * Wavelength coverage: 0.35-1.0um  
      * Spectroscopy resolution: R=1000 (0.35um)  
      * Efficiency: 40%

    4. #### Exo-planet imaging coronagraph (系外行星成像星冕仪) 

    5. #### High-sensitivity THz module (高灵敏度太赫兹模块) 


# Observational Ability
  * ## Multi-color photometry and slitless spectroscopy survey module 
    * ### Survey tasks overview  
      * #### Early scientific observation (早期科学观测)：
        * 2 months for important proposals after successful orbit injection.
      * #### Deep multi-color imaging observation (深度多色成像观测)：
        * 15000 deg^2, focus on |b|>20 & |&beta;|>20
        * more than 2 scans for each region  
        * exposure time: 150s
      * #### Ultra deep multi-color imaging observation (极深度多色成像观测)：
        * 400 deg^2
        * 1 mag deeper
        * more than 8 scans for each region
        * exposure time: 250s
      * #### Slitless spectroscopy (无缝光谱观测)：
        * roughly same with deep multi-color imaging observation
>>>* #### Follow-up (后续成像和光谱观测)：
>>>>* 2500 deg^2, focus on 15<|b|<20
>>>>* more than 2 scans for each region
>>>>* exposure time: 150s

>>* ### Simulation survey
>>>* ![Sky coverage](https://github.com/CSSTsci/GalaxyAGN_science_discussion/blob/main/CSST%20Summary/region.png)   
blue: 16,800 deg^2 deep field    &emsp; red: 400 deg^2 ultra deep field 
>>>* [Coverage v.s. Time](https://github.com/CSSTsci/GalaxyAGN_science_discussion/blob/main/CSST%20Summary/time.png) 

>* ## Multi-channel imaging system 

>* ## Integral Field Spectrograph 
>>* Focus on objects rather than regions: 10h----20 objects; 2h----800 objects
>>* [Surface luminosity v.s. Time](https://github.com/CSSTsci/GalaxyAGN_science_discussion/blob/main/CSST%20Summary/obstime.png) 
>>* Simulation spectrum
>>>* [Elliptical galaxy](https://github.com/CSSTsci/GalaxyAGN_science_discussion/blob/main/CSST%20Summary/elliptical.png) 
>>>* [Weak emission line galaxy](https://github.com/CSSTsci/GalaxyAGN_science_discussion/blob/main/CSST%20Summary/WELG.png) 
>>>* [Strong emission line galaxy](https://github.com/CSSTsci/GalaxyAGN_science_discussion/blob/main/CSST%20Summary/SELG.png) 
>>>* [Type I AGN](https://github.com/CSSTsci/GalaxyAGN_science_discussion/blob/main/CSST%20Summary/TypeIAGN.png) 

>* ## Integral Field Spectrograph Exo-planet imaging coronagraph

>* ## High-sensitivity THz module    
>>* ### Parameters
<table>  
        <tr>
            <th>frequency range</th> <th>bandwidth</th> <th>resolution</th> <th>sensitivity</th>  <th>beam width</th> 
        </tr>
        <tr>
            <th>0.41-0.51 THz</th> <th>2GHz</th> <th>100kHz</th> <th>150mK</th> <th>100''</th> 
        </tr>
</table>

>>* ### Observing mode: Position switching (位置切换) & On The Fly (OTF)

# Scientific Targets

>* ## Dark Energy, Dark Matter, and the Formation and Evolution of Cosmic Structure (暗能量、暗物质和宇宙结构形成和演化)
>* ## the Origion and Evolution of Galaxy (星系起源与演化)
>* ## AGN & the Formation and Evolution of SMBH (活动星系核和超大质量黑洞的形成和演化)
>* ## Exoplanet, Astrometry, and Solar system (太阳系外行星、天体测量和太阳系天体)


# Scientific research contents
> ## 1. Cosmology
>> ### 1.1 Dark Energy
>>>* #### BAO & RSD: 50,000,000 slitless spectrums of z<1.5 galaxies
>>>* #### Weak lensing
>>>* #### Strong lensing:  FRB,SNs,Kilo Nova

>> ### 1.2 Dark Matter
>>>* #### Particle properties: Cold or warm? Axion? Self-interaction? Galaxy cluster.
>>>* #### Constrain of cosmology parameters

>> ### 1.3 Neutrino
>>>* #### Mass 

>> ### 1.4 Gravity
>>>* #### Modified gravity

>> ### 1.5 Primordial pertubation
>>>* #### Power spectrum

> ## 2. Galaxies and AGN
> TBD?

> ## 3. Local Cosmology
>> ### 3.1 The Frontier, Dark Matter Distribution, and Formation history of Milky Way
>>>* #### Stellar basic information: Effective temperature, metallicity, log g......

>> ### 3.2 The Multiple Populations and Dynamic Evolution of Stellar Clusters.  

>> ### 3.3 Structure and Dark Matter Distribution of Local Galaxies 
>>>* #### Finding satellites, dwarf galaxies of local galaxies (e.g. M31)
>>>* #### Matter distribution of satellites
>>>* #### Formation history of satellites
>>>* #### Proper motion catelogue of local objects
>>>* #### Age-metallicity relation

>> ### 3.4 Extinction Law of Milky Way and Local Galaxies

> ## 4. Others
>> ### 4.1 Solar System
>> ### 4.2 Transient Sources and Variable Sources