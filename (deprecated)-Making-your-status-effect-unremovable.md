# In 1.1.0 it is done with datapacks. See readme file

After registering your status effect, cast it to "[Unremovable](https://github.com/Xires87/UnremovableEffects/blob/master/src/main/java/net/fryc/unremovableeffects/interfaces/Unremovable.java)" and call "setUnremovable" method:
```java
@Override
public void onInitialize() {
        [...]
	ModEffects.registerEffects(); // <--- registering status effects
	((Unremovable) ModEffects.EXAMPLE_EFFECT).setUnremovable(true); // <--- making EXAMPLE_EFFECT unremovable with milk
}
```
(you don't have to implement "Unremovable", [StatusEffect already implements it](https://github.com/Xires87/UnremovableEffects/blob/master/src/main/java/net/fryc/unremovableeffects/mixin/StatusEffectMixin.java))

**OR**

you can just override "isUnremovable" method

Thats all
