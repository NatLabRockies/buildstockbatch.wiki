You are likely here because you got an error from the validation step about increasing the number of options or costs. Here's how you do that.

Modify `constants.rb` so that `NumApplyUpgradeOptions` and `NumApplyUpgradesCostsPerOption` are each greater than or equal to the number in your project as reported by the validation error.

Constants.rb locations:

* [ResStock](https://github.com/NREL/resstock/blob/develop/measures/ApplyUpgrade/resources/constants.rb)
* [ComStock](https://github.com/NREL/ComStock/blob/main/resources/constants.rb) (the methods to change are towards the bottom)

Then run the following command to update the measure. A matching version of `openstudio` to the one in ResStock or ComStock will need to be in your path.

```
openstudio measure -u measures/ApplyUpgrade
```

If you are working on Eagle, OpenStudio will need to be run from Singularity as follows:

```bash
module load singularity
cd ~/resstock. # or wherever you cloned the resstock repo
singularity exec /shared-projects/buildstock/singularity_images/OpenStudio-3.6.1.bb9481519e-Singularity.simg openstudio measure -u measures/ApplyUpgrade
```

You may need to change the path of the Singularity image above to match the version of OpenStudio you are using.