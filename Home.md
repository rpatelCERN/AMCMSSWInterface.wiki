# AMSimulation
======================================
Integrated AM Simulation Code in CMSSW

First build a stable working area following the recipe here:

https://gist.github.com/jiafulow/328683807ab2590b43d2  (PART I)

From the forked version I am using you can take the stable version of the latest Linearized Track fitter:

git clone -b production_v1 https://github.com/rpatelCERN/LinearizedTrackFit.git

git clone https://github.com/rpatelCERN/SLHCL1TrackTriggerSimulations.git

cd SLHCL1TrackTriggerSimulations

git checkout v2.CMSSW

cd ../


git clone https://github.com/rpatelCERN/AMCMSSWInterface.git

Finally just remove the directory from Jia Fu:
rm -rf SLHCUpgradeSimulations
git clone https://github.com/rpatelCERN/SLHCUpgradeSimulations.git



For Input Track Trigger Ntuples, they are available on lxplus eos (all for trigger tower 27):
* Min Bias Gen SIM for PU Mixing are taking using the Z2Star Tune Ntuples from the TTI group: 
  * /store/group/dpg_trigger/comm_trigger/L1TrackTrigger/620_SLHC10/Extended2023TTI/MinBias
* Muons (noPU and PU140): /eos/cms/store/user/rpatel/MuonTT/  
  * Generated with these executables: pset_SingleMuon_ttMuonsNoPU.py  pset_SingleMuon_ttMuonsPU140.py