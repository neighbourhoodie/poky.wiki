# Setting up Performance test report
## Links
Example report: [Performance test report HTML
](https://autobuilder.yocto.io/pub/non-release/20240117-15/testresults/buildperf-alma8/perf-alma8_master_20240117090048_663f180574.html)

Data: [Data in yocto-buildstats repo](https://git.yoctoproject.org/yocto-buildstats/commit/?h=perf-alma8/master/qemux86&id=76b90ef0c1d50f578b4fd5ba965d70a8c0ded0c8)

Report code: [Report code in poky repo](https://git.yoctoproject.org/poky/tree/scripts/oe-build-perf-report)

Notes: [Notes in google docs](https://docs.google.com/document/d/175Hd3W_OGtf0YgX7vaQF5juyFniqiK2Lsj2W9Is8MY8/edit)

## Setup

Clone both the report and data repo:
```bash
# clone poky from Neighbourhoodie fork
git clone https://github.com/neighbourhoodie/poky.git

# clone data buildstats from Yocto gitweb
git clone https://git.yoctoproject.org/yocto-buildstats

```

Next `cd` into the poky repository and run the following to build the report HTML:
```bash
./scripts/oe-build-perf-report -r "LOCAL_PATH_YOCTO_BUILDSTATS" --branch "master" --commit "663f1805742ff6fb6955719d0ab7846a425debcf" --branch2 "master" --html > test.html
```
Note:
- Add your local path to the `yocto-buildstats` repo
- The above command builds the report in a file called `test.html`. You can access it in the root directory in poky.

Sending patch fixes wiki: https://github.com/neighbourhoodie/yocto-metrics/wiki#cve-patch-contributing-through-mailing-lists
