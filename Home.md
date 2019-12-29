# Convert GSB data to complex time series for DSPSR
Documentation for the analysis of GMRT legacy baseband data. 
For every observation GSB writes out five files, 4 data files two for each polarization and one file containing the timestamp of the observation. The data is jumble up and not in sequence. This code will rearrange the data and make it friendly for DSPSR.  

## Usage
This repo has the code for `gsb2dat`. This takes five files as input `file_R1`,`file_R2`, `file_L1`, `file_L2` and `file_timestamp`. For example, one of the april 25th 2016 observation files are `  B1937+21.250416.1280.30ns.Pol-R1.dat`, `B1937+21.250416.1280.30ns.Pol-R2.dat`, `B1937+21.250416.1280.30ns.Pol-L1.dat`, `B1937+21.250416.1280.30ns.Pol-L2.dat` and `B1937+21.250416.1280.30ns.timestamp`. The output will have two files complex timeseries file (with `.dat` extention) and a header file for DSPSR with `.hdr` extension.

```
gsb2dat -r1 <file_R1> -r2 <file_R2> -l1 <file_L1> -l2 <file_L2> -t <file_timestamp> -f <frequency> -n <number of subbands> -s <source_name> -cuda 1 -o <out_file> 
```
`<frequency>` lower edge frequency.

`<out_file>` do not git any extention of the outfile name. 

`-cuda` option use `1` for Tapti and `0` for Aryabhatta. 
  
Here is the command line instruction I have used for B1937+21 data.

```
/home/arun/GP_work/gsb2dat/gsb2dat -r1 /data/25apr2016/node33R1/B1937+21.250416.1280.30ns.Pol-R1.dat -r2 /data/25apr2016/node33R2/B1937+21.250416.1280.30ns.Pol-R2.dat -l1 /data/25apr2016/node34L1/B1937+21.250416.1280.30ns.Pol-L1.dat -l2 /data/25apr2016/node34L2/B1937+21.250416.1280.30ns.Pol-L2.dat -o B1937_gsb -f 1292 -n 64 -s B1937+21 -t /data/25apr2016/node33R1/B1937+21.250416.1280.30ns.timestamp
```

The output timeseries from the `gsb2dat` will be an input to DSPSR. here is the example of usage.

```
dspsr B1937_gsb.dat -E B1937+21.par -cuda 1 -b 128 -L 10 -O B1937_gsb -A
``` 

output file is `B1937_gsb.ar`.

You can plot the file using

```
psrplot -N 2x1 -p time -p freq+ -j dedisperse -j pscrunch -j :0:fscrunch -j :1:tscrunch -D /cps B1937_gsb.ar
```
