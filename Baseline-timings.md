# baselinetimings.py 
This file provides a simple runtime unittest for the major components of the GTG. Namely, 
(1) reading the infrared satellite files into an array for analysis (iomethods.read_data)
(2) finding the cloud elements from these cloud elements (mccSearch.find_cloud_elements) i.e. creating the graph. Approaches for timing either using (a) infrared to find the cloud element and simultaneously find corresponding areas in precipitation data the same time, or (b) only use infrared data to find the cloud elements (then separately find the corresponding areas in precip data are available.
(3) finding cloud clusters (mccSearch.find_cloud_clusters) i.e. pruning the graph
(4) finding the MCC features (mccSearch.find_MCC)

The data used in the studies here can be found in this repo (baselinDataDir.zip)
