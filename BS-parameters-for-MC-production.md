**General idea:** create a new set of VtxSmearing parameters in [this file](https://github.com/cms-sw/cmssw/blob/CMSSW_10_2_X/IOMC/EventVertexGenerators/python/VtxSmearedParameters_cfi.py).

**1.** have the (averaged over the period you’re interested in) BS x, y, z and sigma z handy  
**2.** you also need the position of the BPIX barycentre  
**3.** apply a translation of -BPIX to your BS, so that the centre of the reference frame coincides with the position of the BPIX barycentre. These are the x,y and z coordinates to be passed to the vtx smearing module  
**4.** now onto beta* and emittance: beta* you take from the LHC beam parameters during the relevant run whereas the emittance can be computed from https://lpc.web.cern.ch/lumi2.html, using sigma_x, sigma_y and beta star  
  **4.1** in the emittance formula you’ll have to choose between sigma_x and _y, and you’ll probably see the two differ slightly. In pp runs this is due to a small tilt wrt the beam z direction and the sigma with the lowest value is the one closest to the actual beam transverse width  
  **4.2** the machinery takes in the non-normalised transverse emittance in cm, you’ll need to plug in a 10^2 factor to the number you get from the calculator