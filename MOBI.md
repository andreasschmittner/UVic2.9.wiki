MOBI code is contained in two files **npzd_src.F** and **npzd.h**. 

**npzd.h** contains indices and parameters shared by different routines.

It is structured as a vertical column model with three subroutines. <p>
1. **mobi_init** initializes parameters and indices
2. **mobi_driver** calculates sources and sink terms for the whole water column
3. **mobi_src** calculates sources and sink terms for one vertical grid box

In UVic **mobi_init** is called by **set_mom.F** and **mobi_driver** is called by **tracer.F**.



