Welcome to the MCGeneration wiki!

--ttjj for 5F--
<pre>
set group_subprocesses Auto
set ignore_six_quark_processes False
set loop_optimized_output True
set gauge unitary
set complex_mass_scheme False
import model sm
define p = g u c d s b u~ c~ d~ s~ b~
define j = g u c d s b u~ c~ d~ s~ b~
define l+ = e+ mu+
define l- = e- mu-
define vl = ve vm vt
define vl~ = ve~ vm~ vt~
import model loop_sm
generate p p > t t~ j j [QCD] @0
add process p p > t t~ g g [QCD] @1
output NLO_ttjj
</pre>
+++++++++++++++++