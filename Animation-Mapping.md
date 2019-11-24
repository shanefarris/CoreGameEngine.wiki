
## Animation Mapping:
{toc}

## Purpose:
This describes the functionality and use for assigning animations to object in a scene, and mapping them to sounds and states.

### Overview:
Anything in a scene can be animated, and play a sound for that animation.  Right now players, and game objects are setup for this functionality only.  Mapping requires an STL map that uses an '''E_ANIM_STATE''' as the key to the '''SoundToAnimation*''' structure.
(((Note: See AnimationMapping.h)))

The reason there is no animation manager is game objects, items, and especially players may have specific logic for updating their animation.  The CPlayer can have the entire update process overridden.

## Mapping:
Code:
@@
typedef Map<E_ANIM_STATE, SoundToAnimation*> m_AnimationMaps;

m_AnimationMaps[EAS_IDLE] = new SoundToAnimation("Idle", "idle.ogg");
m_AnimationMaps[EAS_WALK] = new SoundToAnimation("Walk", "walk.ogg");
m_AnimationMaps[EAS_RUN] = new SoundToAnimation("Run", "running.ogg"); 
@@

XML:
@@
<AnimationMapping meshname="" idle="" walk="" run="" sprint="" dieing="" dead="" crawl="" shoot="" reload="" kneel="" prone="" runshoot="" hit="" melee="" jump="" aimstand="" 
idle_sound="" walk_sound="" run_sound="" sprint_sound="" dieing_sound="" dead_sound="" crawl_sound="" shoot_sound="" reload_sound="" kneel_sound="" prone_sound="" 
runshoot_sound="" hit_sound="" melee_sound="" jump_sound="" aimstand_sound="" />
@@

### Notes:
* For mapping players, implement the '''CPlayer::SetupMapping()''' method.
* There are 2 areas in Core that update and run animations: CPlayer and CGameObject.  An inventory item animation is done through the contained game object.
