   When `save.setup=1`, MAOS will save the geometry data created before
   entering simulation to files in folder setup. When `save.recon=1`, the
   tomography and DM fitting matrices are also saved, which takes space and are
   not enabled by `save.setup=1`.

   The following explains each file. Not all of them may exist, depending on set
   of options. 
  
   The suffix of the file names are omitted.

|   Bin File name | Description |
|-------------|-----------------|
|   actslave  | The slaving operator|
|   ahst_GM   | ad hoc split tomography, model to gradient operator|
|   ahst_MCC  | ahst, model cross coupling matrix.|
|   ahst_Mdm  | ahst, the NGS mode defined on DM grid|
|   ahst_Pngs | ahst, ngs mode removal operator from DM commands|
|   ahst_Ptt  | ahst, tip/tilt removal operator from DM commands|
|   ahst_Rngs | ahst, ngs mode reconstructor|
|   ahst_Wa   | ahst, the weighting using science field.|
|   aloc      | DM actuator grid.|
|   ploc      | The coarse sampled grid on aperture for reconstruction|
|   xloc      | The tomography grid.|
|   TT        | The global tip/tilt modes for wfs|
|   PTT       | The global tip/tilt removal operator for wfs|
|   saneai    | The inverse of nea^2 used in tomography (rad^2)|
|   W0        | The W0 weighting defined on ploc. |
|   W1        | The W1 weighting defined on ploc.|
|   aper_locs | The fine sampled grid on telescope aperture.|
|   aper_amp  | Telescope aperture amplitude defined on aper_locs|
|   aper_mcc  | modal cross-coupling matrix for modes defined on aper_locs|
|   FLM       | Fit left hand side operator, sparse matrix|
|   FLU       | Fit left hand side operator, Low rank U matrix|
|   FLV       | Fit left hand side operator, Low rank V matrix|
|   FRM       | Fit right hand side operator, sparse matrix|
|   FRU       | Fit right hand side operator, Low rank U matrix|
|   FRV       | Fit right hand side operator, Low rank V matrix|
|   GA        | Gradient operator from aloc.|
|   GP        | Gradient operator from ploc.|
|   GX        | Gradient operator from xloc.|
|   HA        | Ray tracing from aloc to ploc along fit directions|
|   HXF       | Ray tracing from xloc to ploc along fit directions|
|   HXW       | Ray tracing from xloc to ploc along wfs directions|
|   L2        | Laplacian regularization on xloc|
|   NW        | Low rank terms in fitting|
|   NW2       | Adjusted low rank terms by slaving.|
|   powfs0_area         | The subaperture area|
|   powfs0_dtf0_nominal | The nominal of DTF|
|   powfs0_dtf0_si      | The si of DTF|
|   powfs0_etfprep0_2d  | The elongation transfer function|
|   powfs0_GP           | The gradient operator from ploc.|
|   powfs0_GS0          | The gradient operator from aper_locs.|
|   powfs0_i0           | The subaperture time averaged image for matched filter|
|   powfs0_gx           | The pixel by pixel x gradient of i0|
|   powfs0_gy           | The pixel by pixel y gradient of i0|
|   powfs0_imcc         | The inverse of model cross-coupling matrix of piston/tip/tilt modes|
|   powfs0_loc          | The grid for all subapertures (grouped by subapertures)|
|   powfs0_amp          | The amplitude defined on powfs0_loc|
|   powfs0_llt_loc      | The aperture grid of the uplink laser launch telescope (LLT)|
|   powfs0_llt_amp      | The aperture amptidue of LLT defined on powfs0_llt_loc|
|   powfs0_llt_imcc     | The inverse of model cross-coupling matrix of p/t/t modes for LLT|
|   powfs0_srot         | The orientation of each subaperture wrt LLT|
|   powfs0_srsa         | The distance of each subaperture from the LLT|
|   powfs0_mtche        | The matched filter gradient estimator|
|   powfs0_pts          | The lower left grid point of each subaperture.|
|   powfs0_saloc        | The lower left corner of each subaperture|
|   powfs0_sanea        | The subaperture noise equivalent angle(nea) in rad^2|
|   powfs0_saneaxy      | The nea along x/y directions in rad^2|
|   powfs0_saneaixy     | The inverse of nea along x/y directions in rad^-2|
|   powfs0_saneara      | The subaperture nea along r/a directions in rad^-2|
|   powfs0_sepsf        | The subaperture short exposure psf (tip/tilt removed)|
|   powfs0_sodium       | The sodium layer profile|
|   powfs0_sprint       | which subapertures to print|
|   powfs0_GS0          | The averaging gradient operator from pts.|
|   powfs1_ZS0          | The ztilt best fit gradient operator from pts.|