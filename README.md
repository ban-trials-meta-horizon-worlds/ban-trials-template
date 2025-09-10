# 🎮 Ban Trials Template - Remix Guide & Lessons Learned

| ```Shared Struggle Creates Strongest Bonds```

The **Ban Trials Template** is a **plug-and-play template with modular systems** that creators can easily remix to build their own high-stakes, community-driven worlds. This isn't just another template—it's a complete architectural framework designed from the ground up to be extended, modified, and transformed into your unique vision.

---

## 🌟 Why Ban Trials is a great system for community events in Horizon Worlds

### The Perfect Storm for Community Gaming

The Ban Trials system isn't just another game mechanic—it's a **a viral social event waiting to happen**. Here's why this design philosophy creates such a experiences that naturally unites players:

#### 🤝 **Forced Collaboration: Impossible Alone, Inevitable Together**
- **Challenges designed to REQUIRE multiple people** working together
- When you fail, you NEED others to revive you or use your knowledge to help them get further.
- Veterans become guides, newcomers become essential team members
- Every player matters because every attempt counts

#### 💥 **One Shot, Real Stakes: The Psychology of Consequences**
The "one try" mechanic transforms casual play into memorable moments:
- **Genuine tension**: Your palms sweat because failure means waiting for rescue
- **Water cooler moments**: "Remember when we all got banned at door 47?"
- **Natural storytelling**: Every attempt becomes a story worth sharing
- **Social currency**: Being the one who can help others becomes prestigious
- **Community legends**: "That person soloed to room 73 before getting banned!"

#### 📺 **Streamer's Paradise: Content That Creates Itself**
Ban Trials is **perfectly engineered for the streaming era**:
- **Audience participation at scale**: Streamers can mobilize their entire chat
- **Natural drama**: Watch 100 viewers systematically get banned trying different doors
- **Hero moments**: The streamer becomes a general coordinating their army
- **Viral potential**: "Streamer needs 500 people to beat impossible ban trial challenge"

**Example scenario**: *A challenge with 10 sequential rooms, each with 10 doors but only one correct path. With a 1-in-10 chance per room, you'd need 10^10 attempts for brute force. A streamer with 1,000 viewers could coordinate a massive assault, with banned players guiding newcomers through Discord, creating an epic community achievement when finally conquered.*

#### 🔄 **The Viral Loop of Community Growth**
1. **Players fail** → Need help → **Invite friends**
2. **Friends join** → Form teams → **Create strategies**
3. **Teams coordinate** → Share tactics → **Build wikis/guides**
4. **Community grows** → Develops culture → **Attracts streamers**
5. **Streamers broadcast** → Viewers join → **Cycle amplifies**

#### 🎭 **Social Dynamics That Emerge Naturally**
- **The Veterans**: Banned players become coaches from the sidelines for the remainder of the challenge period.
- **The Scouts**: Sacrifice themselves to figure out the next steps
- **The Strategists**: Discord generals coordinating attempts
- **The Legends**: Those who've beat the odds and reached the the end on their own!

#### 🏆 **Why This Works Specifically in Horizon Worlds**
- **Proximity voice chat** enables natural team formation
- **Persistent worlds** mean progress matters across sessions
- **Social psychology** makes shared struggle more intense
- **Cross-platform** allows streamers to coordinate from desktop while viewers play in VR, web, and mobile.

### The Bottom Line: Shared Struggle Creates Strongest Bonds

When 100 strangers work together for hours to crack an impossible challenge, when a streamer's entire community rallies to beat a world, when someone you've never met sacrifices their attempt to scout ahead for you—that's when virtual worlds become real communities.

**Ban Trials doesn't just create games. It creates stories, friendships, and moments that players will talk about for years.**

---

## 🚀 What this Template offers?

- ✅ A **fully functional template** ready to use out of the box
- ✅ A collection of **plug-and-play systems** that work independently
- ✅ An **easily remixable world** with clear modification points
- ✅ A **modular architecture** where each component can be extracted and reused

---

## 🎯 Core Vision & Design Philosophy

### The Ban Trials System
**An unforgiving system designed to unite players**

- **Impossible alone**: Challenges require community collaboration
- **Community-driven**: Players must work together to succeed
- **High-stakes**: Real consequences for failure (temporary bans)
- **Cyclical**: Weekly resets or objective-based progression

### Architectural Principles
- **Flexible foundation**: Works with ANY game style
- **Creative freedom**: Customize without losing core functionality
- **Easy integration**: Leverage systems in unexpected ways
- **Performance-first**: Optimized for Horizon Worlds' constraints

---

## 🏗️ Modular Architecture Breakdown

### 📦 Core Components You Can Extract & Reuse

#### 1. **CommandManager.ts** - The Orchestrator
- **What it does**: Implements the Command design pattern for event-driven architecture
- **Use it for**: Any world needing complex action management
- **Extract for**: Building RPG systems, puzzle mechanics, or interactive narratives
- **Key feature**: Fire commands from anywhere, chain events seamlessly

#### 2. **ChallengeManager.ts** - The Challenge Engine
- **What it does**: Orchestrates room-based challenges with persistent tracking
- **Use it for**: Escape rooms, dungeon crawlers, one-shot obby courses
- **Extract for**: Any sequential challenge system
- **Modifiable**: Swap challenge types without touching core logic

#### 3. **GameManager.ts** - The Rule Enforcer
- **What it does**: Handles player states, banning, and world rules
- **Use it for**: Tournament systems, elimination games, permission systems

#### 4. **TemplateWorldManager.ts** - The Coordinator
- **What it does**: Connects UI, buttons, and world interactions
- **Use it for**: Learn how to do specific ban trials operations

#### 5. **Lerp.ts** - The Animator
- **What it does**: Expands Horizon's animation capabilities
- **Use it for**: Smooth transitions, dynamic effects, procedural animations
- **Extract for**: Any world needing code-driven animations

#### 6. **Button.ts** - The Interaction Model
- **What it does**: Diegetic button system using step-on triggers
- **Use it for**: Immersive interactions without breaking presence
- **Philosophy**: Physical interactions > GUI buttons (and works great for VR immersion)

#### 7. **Singleton.ts & Behaviour.ts** - The Foundation
- **What it does**: Essential Meta-provided patterns for componentization
- **Always include**: These are fundamental to Horizon Worlds development

---

## 🎮 Game Ideas & Implementation Examples

### 100 Maze Levels
- Use `ChallengeManager` for progression
- Implement revival mechanic through `GameManager`
- Add monsters using `CommandManager`

### 100 Trivia Questions
- Leverage `Room.ts` for question display
- Timer implementation via `CommandManager`

### 100 Dungeon Floors
- Roguelike mechanics using `ChallengeData.ts` configurations
- Team revival system through `GameManager.getOrCreatePlayerData()`
- Difficulty scaling as you rise through the floors

### 100 Obby Courses
- Have friends revive you
- Team-based obstacle course
---

## 📚 Usage Guide

### Quick Start (5 Minutes)
1. **Download the template** from Horizon Worlds
2. **Open in Desktop Editor** (blazing fast compilation!)
3. **Modify `ChallengeData.ts`** with your challenges
4. **Test locally** then publish as private world
5. **Iterate** based on multiplayer testing and on different devices (Desktop, VR, Mobile)
6. Everything working well - publish as a public world

### Customization Workflow

#### Configure Challenges
```typescript
// In ChallengeData.ts
export type ChallengePlayerPersistentData = {
  lastAttemptedChallenge: number,
  lastAttemptedIteration: number,
  canAttemptChallenges: boolean,
}

export type ChallengeWorldPersistentData = {
  currentChallenge: number,
  currentIteration: number,
  furthestRoomReached: number
}

export type ChallengeSet = {
    id: number,
    title: string,
    rooms?: ChallengeData[]
};

export type ChallengeData = {
  id?: number;
  question?: string;
  choices? : RoomChoice[];
}

export type RoomChoice = {
  value: string,
  isAnswer: boolean 
}
```

#### Implement Game Logic
```typescript
// In Room.ts
// Add your specific room mechanics
// The template handles the ban/unban logic for you!
// Just broadcast this event whenever you want to mark a room as completed or failed
this.sendLocalBroadcastEvent(
this.onChoiceMade,
  { room: this, players: getPlayers(), correctChoice: true/false }
);
```

#### Unban Mechanics
```typescript
// UNBAN ALL PLAYERS (e.g., challenge completed, weekly reset, etc)
const challengeManager = ChallengeManager.getInstance();
let worldData = challengeManager.getOrCreateWorldData();
worldData.currentIteration += 1;
challengeManager.setWorldData(worldData);

// UNBAN SINGLE PLAYER (e.g., revival mechanic)
let playerData = challengeManager.getOrCreatePlayerData(player);
playerData.canAttemptChallenges = true;
challengeManager.setPlayerData(player, playerData);
```
---

## 💡 What You Can Learn & Extend

### Technical Skills
- **TypeScript in VR**: Real-world application of TS in spatial computing
- **Persistent Variables**: Persistent world variables are shared across world instances. Store player list in individual Player persistent variables instead of in World persistent data.
- **Event-Driven Architecture**: Command pattern implementation
- **Performance Optimization**: Working within platform constraints

### Design Patterns
- **Singleton Pattern**: Instance management across components
- **Command Pattern**: Decoupled action execution
- **Component Architecture**: Modular, reusable systems
- **State Management**: Persistent data handling

### Creative Applications
- **Social Mechanics**: Forced collaboration design
- **Consequence Systems**: Meaningful failure states
- **Progression Design**: Multi-path challenge structures
- **Community Building**: Shared struggle mechanics

---

## 🛠️ Platform Insights & Best Practices

### Horizon Worlds Reality Check (2025)

The platform is **young but rapidly evolving**. Here's what we've learned:

#### The Good ✅
- **World Desktop Editor is blazing fast** for opening worlds, compiling scripts, and testing
- **Component-based architecture** aligns perfectly with VR development needs
- **TypeScript support** brings professional development practices to VR
- **Persistent variables** enable complex game states through an easy to use API layer

#### The Challenges ⚠️
- Desktop editor behavior differs from published worlds—always test in headset with multiple players
- Source control limitation: the auto save feature is nice, but not being able to save changes at specific points can put you in a bad position.
- Performance considerations require creative solutions
- Platform features are still evolving

#### Pro Developer Tips
1. **Test incrementally**: Small changes, frequent tests
2. **Use the Command Pattern**: As your world gets complex, it will help you bypasses tight coupling
3. **Singletons**: be careful with overusing singletons. Try using event based community along with a game state data.

---

## 🤝 Collaboration & Support

### Want to Collaborate?
We'd love to help you achieve your vision!
- Feel free to reach out to us on Horizon Worlds and create issues in this repo/organizaiton.

### Remixing Questions

**Q: Can I change the ban mechanics to something else?**
A: Absolutely! The "ban" is just one implementation. Use the same system for lives, energy, tickets, or any consumable resource.

**Q: How do I add more rooms?**
A: Add room configurations to `ChallengeData.ts` and ensure each room has the `Room.ts` component attached. You may also spawn rooms programatically.

**Q: Can I mix this with other templates?**
A: Yes! The modular design means you can extract any manager and integrate it into existing worlds.

---

**Ready to create something impossible alone?**

Start remixing today! 🚀
