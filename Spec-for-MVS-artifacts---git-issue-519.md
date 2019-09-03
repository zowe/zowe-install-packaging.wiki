

Add the following lines to zowe-install.yaml

`install:`
  `# High Level Qualifier of SZWE* data sets`
  `# default {userid}.ZWE{zowe_version}`
  `hlq=`

`# Data sets that Zowe will be configured into`
`datasets:`
  `# PROCLIB data set name`
  `# default {userid}.ZWE{zowe_version}.CUST.PROCLIB`
  `proclib=`
  `# PARMLIB data set name`
  `# default {userid}.ZWE{zowe_version}.CUST.PARMLIB`
  `parmlib=`
  `# Miscelaneous JCL data set name`
  `# default {userid}.ZWE{zowe_version}.CUST.JCL`
  `jcllib=`

This then results in the following files being installed into Data Sets

`{hlq}.SZWEAUTH`
     `ZWESIS01`
`{hlq}.SZWESAMPE`
     `ZWESECUR`
     `ZWESISPRG`
     `ZWESIP00`
     `ZWESISCH`
     `ZWESISTC`


`{hlq}.ZWE130.CUST.JCL`
     `ZWESECUR`
`{hlq}.ZWE130.CUST.PROCLIB`
     `ZOWESVR`
     `ZOWEZSS`
