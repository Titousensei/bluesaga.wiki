Quests are easy to add by writing small scripts in a text file.

## Example:

    ### q3 / I'm hungry!
    NpcId: 1
    ParentQuestId: q36 / First quest
    GetItem: 94 * 3
    Level: 1
    Description:
        West of the tree house there is a hole in the ground leading down to a larva den.
        Kill larvas in order to get 1 specimen of larva juice and bring it back to the innkeeper Iglith.
    QuestMessage:
        We just fed you the last larva soup in the house!!
        Due to all people we've taken care of, food has been scarce lately.
        If you want more food you need to help us get some. Larvas are well known for their delicious juice.
        To the west you will find a hole in the ground, that's their lair.
        Go and hunt down some and bring me their juice so I can prepare more larva-soup for you.
    RewardMessage:
        You did it!
        These larvas will give a real thick and good taste to the soup.
    Reward: 50xp 30cc 123item
    ReturnForReward
    -- example quest from Classic server

## Script Notation:

The first line of each quest must begin with `### ID / title`. The `###` signals a new quest, followed by the quest ID (must be a unique number), an optional `/` and the title of the quest, which will be used in NPC dialogs.

Then, each line must begin with one of the following keywords. Lines starting with `-` are always ignored and can be used to write notes and comments.

**NpcId: [npc ID]** The NPC that will propose the quest.

**ParentQuestId: [quest ID]** For this quest to be available the parent quest with this ID must be completed first.

**Level: [number]** An indication of the level of the quest. Not enforced.

**Description: [text]** The text that will be displayed in the Quest window.

**QuestMessage: [text]** The dialog displayed by the NPC to propose the quest.

**RewardMessage: [text]** The dialog displayed by the NPC when the quest is completed.

**Reward: [list of rewards]** List of rewards for completing the quest. Should be a list of numbers with suffixes `xp` for experience, `cc` for copper coins, `sc` for silver coins, `gc` for gold coins, `item` or `it` or prefix `it` for item ID. Must be separated by spaces.

**NextQuestId: [quest ID]** This quest automatically triggers another quest with this ID.

**QuestItems: [list of item IDs]** At the begining of this quest, you get these items. This is a list of IDs separated by spaces.

**ReturnForReward** (No parameter). After the quest is completed, you must return to the NPC to get the rewards.

*Note about Ids: Id keywords must be followed by an number. The number can have the prefix of a single letter (to remember its type) and can optionally be followed by any text (which will be ignored). See ParentQuestId in example*

*Note about [text] for Messages: Each row of text  for Message keywords will be displayed as one page of dialog.*

*Note about [text] continuation: texts can be written on multiple lines. Indentation of a line of text means that it is a continuation of the previous line. See example Description and Messages.*

### Quest Types:

**GoTo: [area ID]** You must enter a certain area.

**GetItem: [item ID * number]** You must put this number of this item ID in your bag.

**GetItem: [item ID]** You must put one of this item ID in your bag.

**UseItem: [item ID * number]** You must use or consume this number of this item ID.

**UseItem: [item ID]** You must use or consume one of this item ID.

**Kill: [monster ID * number]** You must kill this number of this monster ID.

**Kill: [monster ID]** You must kill one of this monster ID.

**TalkTo: [NpcId]** 

**Story** (No parameters) The NPC is telling a story. No need to accept, the quest is completed after reading the QuestMessage.

*Note: quests without any of these types will be considered `Instructions`. Those cannot be accepted or completed and will always be present in dialogs.*

## Special Keywords:

The following keywords exist but are only used for special quests

**QuestAbilityId: [ability ID]** get an ability before the quest begins (used for Fishing)

**RewardAbilityId: [ability ID]** get an ability as a reward

**LearnClass: [class ID]** change the primary or secondary class of a character

**EventId: [event ID]** trigger a cut-scene animation in the classic server
