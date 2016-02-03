Welcome to the remote-z-scanning-ABCD-optics wiki!

Supplementary Information 1 | Technical constraints. Our goal was to convert a conventional 2D LSM 
into a 3D LSM by adding an external ZSU in front of the xy‐scanners. Ideally, the ZSU should be compact 
and consist of off‐the‐shelf optical and mechanical components. These constraints make it difficult to 
maintain unity magnification and a strict telecentric configuration. Consider, for example, a standard 2D 
LSM with a 40x (20x) objective and a M = 4 telescope formed by the tube lens (L 1 ) and the xy‐scan lens 
(L 2 ). In a single‐lens ZSU, a lens equivalent to a 160x (80x) objective would be required to maintain unity 
magnification. Such a lens would typically have a small focal length. As a consequence, it becomes 
impossible to insert the PBS and QWP between the lens and the xy‐scan mirrors.This problem could, in 
theory, be overcome by a ZSU with a telescope. With a M’ = 4 telescope, for example, identical 
objectives could be used for L o  and L z . However, the dimensions of such an optical system need to be 
very large. Assuming that a separation by ~75 mm is needed between the xy‐scan mirrors and the first 
lens (L 2 ’), f 2 ’ needs to be at least 75 mm. The total length of the ZSU would thus be on the order of 0.6 –
 0.8 m, which is difficult to accommodate in practice.

Supplementary Information 2 | Linear optics analysis of configuration 1 (single‐lens ZSU). We introduce 
the Rayleigh length z_R = pi*w^2/lambda, the complex beam parameter  ![Test](https://github.com/PTRRupprecht/ROIanalysis/blob/master/pictures/Untitled.png), which can also be 
	
, the propagation scheme for Gaussian beams 
written as 
 with the 
complex beam parameters of the incoming ( ) and outcoming ( ) beams, and the linear propagation 
matrix of the system, 
	
. The input beam is assumed to be collimated, i.e. 
	
 via 
depending on the beam width 
, with 
 
	. The optical linear ABCD transfer matrix system of the 
single‐lens configuration can be described as follows, starting from the beam entering the z‐scan lens 
(right) to the focus position after the objective (left): 
1 f
0
1
.
1
1 ⁄ f
0
1 f
f
.
1
0
1
2 f f
f
.
1
1 ⁄ f
f f
f f f f
0
1 f
f
.
1
0
1
2
f
.
1
1 ⁄ f
f f f
0
1 f
.
1
0
f f
f
1
2
f f
f f f f
f
2
f f f
f f
2
f f f
1
1 ⁄ f
.
f
0
1
.
1
0
2f
2
1
.
1
1 ⁄ f
0
1
 
f
 
Using Gaussian beam optics and the ABCD propagation scheme, the displacement in the sample can be 
calculated. We take advantage of the fact that the beam curvature is infinite at the minimum of the 
beam waist, i.e., at the focal position. The condition for the focal position is therefore that the real part 
of the inverse complex beam parameter,  1/ , be zero, which yields a functional relation 
. For 
the initial beam parameter 
	  as introduced above, it can be assumed that   is larger than any 
focal length, mirroring the assumption of a collimated Gaussian beam as input to the system. 
	
If the ideal condition 
f f
2 f f
2
0 is not met, the relation 
35 
 
 
 is non‐linear. For this single‐lens system, axial scanning can lead to prominent over‐ or underfilling of some optical 
apertures, namely the back aperture of the objective. Using the respective part of the ABCD transfer 
matrix, the beam size at the BFA can be calculated: 
2 f f
f f
2 f
f f
 
with the beam diameter entering the system,  . The first term is the simple beam expansion without 
axial scanning. The second term, independent of  , introduces a slight dependence of the BFA filling on 
the scanning position, whereas the third term, which vanishes for 
0, shows a much stronger 
dependence for a typical configurations. 
An overview of the beam path for different focal shifts is given in Supplementary Fig. 2. 



Supplementary Information 3 | Linear optics analysis of configuration 2 (ZSU with telescope). The 
optical linear ABCD transfer matrix of the telescope system can be written in closed form: 
f
f f
2 f f f
f f f
f f
f f
f f 2 f
f f f
f
f f
f f
f f
f f
 
Using Gaussian beam optics and the ABCD propagation scheme, the displacement in the sample can be 
calculated as above: 
2
f f f
f f f
 
This solution is valid if the Rayleigh length   of the input beam is much longer (order of many meters) 
than the focal length of any of the used lenses. This is typically the case. 
The beam diameter in the back aperture of the objective can now be computed: 
f
f
2 f f f
f f f
 
The first term represents the beam expansion by the telescope in the microscope and the second term is 
small. Hence, displacements of the z‐scan mirror have only minimal effects on beam diameter, as 
illustrated in Supplementary Fig. 2. The telecentric lens system therefore linearizes the dependence 
, prevents underfilling of the objective, and magnifies the scan range.


Supplementary Information 4 | Modulation of the field of view. Remote scanning techniques can 
induce a change the extent of the FOV  7 . We examined the FOV in configuration 2 (telescope; f z  = 30 
mm) and found that the size changed modestly as a function of mirror displacement D. The dependence 
of FOV size on D was linear but differed in the x and y direction. Using the linear ABCD scheme we 
calculated the expected size of the FOV based on the deflection angle β at the xy scanners, taking into 
accont the distance   between each scan mirror and the optimal position at the focal points of the relay 
lens and the xy‐scan lens (Supplementary Fig. 4): 
36 
 f f
f
1
	
2f
f f
β 
The first term for the expression of the FOV size arises from xy scanning. The second term includes a 
linear contribution of z‐scanning ( ) and a linear contribution of the non‐ideal distance between the 
scan‐mirrors and the xy‐scan lens ( ). Due to the separation of the scan mirrors,   is different for x‐ and 
y‐direction. Using the distance of resonant and galvo scanners in our LSM (∆
7	mm) we predicted 
1 ), which 
the difference of the slopes of the relationship FOV(w) in x and y directions (
0.060	
was found to be in agreement with experimental observations (Supplementary Fig. 4). Hence, the 
asymmetric modulation of FOV size during z‐scanning can be explained entirely by the fact that the x 
and y scanners cannot be placed at the same position. 