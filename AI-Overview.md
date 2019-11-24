
## AI Overview:
{toc}

### Purpose:
This covers the AI namespace's functionality, and it's plugins.  Main subjects are steering, LoS, A*, and character state.

### AI Line of Sight:
#### Functionality:
The LoS functionality consists of different strategies that can be used.  The player class can use only one of these strategies at a time.  The reason there different strategies are because players could have different capabilities, and also makes it easier for testing.  This also ensures that if one strategy doesn't work, another could next time its used.

#### Design:
Each LoS strategy is a component of the player, and is saved and called from within the player class.  Set the E_LOS_TYPE in the player, and the player class to select the strategy and keep that strategy internally.  The player class has public methods that can be used to test LoS.

##### LoS Built-in Functionality:
(((All strategies inherit from ILineOfSightStrategy)))
* ***CLineOfSightStrategy_Basic***
* ***CLineOfSightStrategy_Triangle***
* ***CLineOfSightStrategy_RangeBasic***

#### Strategies:
* ***Basic***: This is an RTS like strategy, once something is within range they are seen.  This means a player could be face the opposite direction, and once someone is within range, even behind them, they are aware of it.
* ***Triangle***: This is a basic test, if the object/player is within the triangle field of view, then they are seen.
* ***Ranged***: Similar to ***Basic*** but uses ray casts to determine if what they are viewing isn't blocked by an object/player.

### AI And Character State:
#### Terminology:####
Here is some important terms that need to be known before the exact behavior of the AI states can be understood:
* ***Vehicle***: is the agent that is being controlled by the AI steering engine.  Every player has a vehicle that tells the player where to go.
* ***Find State***: is when a vehicle/player is told to find something specific or a specific type of object, but doesn't do anything with it.  It is found and the state is done.
* ***Seek State***: is when a vehicle/player is told to find, and catch/gather something.  Once that object is in a specific distance, or is picked up, the state is done. 

#### Design:
Every state that a player is in inherits from ***CCharacterState***.  This class is updated when the AI (in GOM) is updated.  The state will return a status every time (***E_CHARACTER_STATE_OUTCOME***): SUCCESS, FAILED, WORKING, IMPOSSIBLE.

[imageauto||{UP}/DesignImages/CharacterStates.JPG]

##### Plugins:
The Core engine has support for additional character states by creating a plugin by implementing this interface:

@@
namespace Core
{
  class CPlayer;

  namespace AI
  {
    class CCharacterState;
  }

namespace Plugin
{
  class IAiStateFactory
  {
    public:
      virtual Core::AI::CCharacterState* GetCharacterState(CPlayer* Player) # 0;

    String         LabelName;
    E_PLAYER_STATE Type;
    u32            Level;
  };
}
}
@@

#### Environment Observer: ####
The EO is used as an attached component on each player to check for environmental changes.  An example of a change is if the player sees food, and there character state is in a hungry mode, then the EO will react to that event.  The extent of the EO is based on a radius of the player.  The radius can be different diameters but the EO will check for events within that radius.

* Using the players physics strategy, a volume sphere is created
* During every update if an object with an AI attribute is within that volume, a check will be ran
* * A check is ran to see if it affects the current state of the player, or changes it in any way.
* * Every item that can be checked must have an ***Environment Attribute*** assigned to it in the ***IGameObject*** class.

#### Character State Manager: ####
The CSM is responsible for collecting the loaded AI state plugins and deciding which state a player should be in when asked.  The CSM uses data collected from the EO to decide which state is appropriate and returns the closest state available.

#### Paths and Path Following: ####
Paths are a series of 3d vectors in order from first point to last point and are stored in the character state manager.  The reason for this is the paths are past to the player if a state requiring a path is needed.

#### Character States: ####
The high level purpose of a state is to tell the player what to do, where to go and how to do it.  The end result should be a successful finish and could include a new output like; vehicle, obstacle, or item target.

##### Life cycle: #####
When a state starts it assumes that it was called with the intension of finding something, or going somewhere.  When the state finishes, if it has target vehicle example, it will set that vehicle as the target for that player.  This will ensure that the character state manager can assign a new state based on the outputs this current state gave to the player.  After the state is done, it should be destroyed.

#### AI State Flow: ####
##### CAiState_AttackEnemy: #####
This is a basic attack state against an already found AI target.  This is like a basic attack that you see in most RTS games.

Within the player's update loop:
* Check to see if we have an AI target
* * If no target, then failed
* Check the targets health
* * If dead, then success
* Check if we have a weapon
* * If we have a weapon then check our distance
* * * If we are within distance, the use the weapon
* * * If we are out of range, then pursue

(((Note: The AI state assumes the proper weapon is already selected.)))

### A Star Path Finding: ###
#### Terminology: ####
* ***Closed list:*** Nodes that do not need to be tested.
* ***Open list:*** Nodes that need to be tested.
* ***Node:*** Information on a particular tile.
* ***Heuristic:*** Is the estimated distance from any given tile to the destination (which we'll call the "goal
node").
* ***Cost:*** Is the movement cost to reach that tile, which is accumulated while you search the map.

#### Implementation: ####
There are two high level strategies that can be used.  One is to use one single grid for the entire level, and the other is to use a A* manager to create and get paths/grids from a number of grids on the level.  The manager is not done, and may not be needed, but the option is there if/when its completed.  Using one grid is faster, but would probably take more memory.

##### Example Code: #####
Creating a grid:
@@
// Node creation
Vector<Vector3> positions;
for(int x # xStart; x < xEnd; x++)
{
	for(int y # yStart; y < yEnd; y++)
	{
		// Create the node
		Vector3 pos(x * spacing, 1, y * spacing);
		positions.push_back(pos);
	}
}
m_AStarGrid->AddNodes(positions);
@@

Assigning neighbors:
@@
// Assigning neighbors (both ways)
Vector<Vector3> from;
Vector<Vector3> to;
for(auto it # m_AStar->GetNodes()->begin(); it !# m_AStar->GetNodes()->end(); it++)
{
	// Get north
	auto neighbor # m_AStar->GetNode((*it)->GetPosition() + Vector3::UNIT_Z * spacing);
	if(neighbor)
	{
		(*it)->AddNeighbour(neighbor);
		neighbor->AddNeighbour((*it));
		from.push_back(Vector3(neighbor->GetPosition()));
		to.push_back((*it)->GetPosition());
	}
@@

Finding a path:
@@
Vector<Vector3> path;
m_AStar->CreatePath(path, Vector3::ZERO, Vector3(570, 0, 570));
player->SetAiPathPoints(path);
@@