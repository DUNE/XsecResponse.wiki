**Welcome to the XsecResponse wiki!**

XsecResponse is a program orginally developed for T2K to produce binned cross-section splines and has been repurposed to work on DUNE data files. The spline files are produced in MaCh3 format. It requires DUNE CAFs and weight files as inputs. The weight files are produced by a program called nusystematics.

The event-by-event responses from the weight files are binned into the the analysis binning variables. A cubic interpolation is then performed between the knots. This produces a response function for each cross-section systematic, analysis variable bin and interaction mode.

**How to use:**

bin/make_xsec_response
-w /path/to/caffile.root
-m /path/to/wgtfile.root
-o path/to/desired/outputfile.root
-selec {nue or numu}