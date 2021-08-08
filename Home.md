

icc is not recommended to compile tensorflow: https://github.com/tensorflow/tensorflow/issues/25896

Unfortunately it takes longer than 6 hours to build tensorflow, so these jobs are getting killed by microsoft. I think the only solution here is to just create a singularity image with the build environment, then try to build locally.