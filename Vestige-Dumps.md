This page contains a dump of existing LootTableDatas, LootListDatas and EquipmentDatas (as of Early Access Patch 0.2.8) which can be used to modify existing loot tables and or Vestiges. See [this dump](https://pastebin.com/raw/E0Lb59X9) for more detailed stuff (like what each LootList and LootTable contains). Additionally, see [this dump](https://pastebin.com/raw/cpbdKJUW) for StatDatas and StatusEffectDatas.

## EquipmentData
A class representing Vestiges. The exact members are probably worth studying. As an example, the following code snippet would change the rarity of Outlawed Works to common and change its Magic Power bonus to 420. [Image](https://cdn.discordapp.com/attachments/1158478093984481410/1159613074588844122/image.png?ex=6531a8d5&is=651f33d5&hm=72ff2d821956f74d4e7f5e9e704adef5563242343c28b127eac22e1dbd13b2c9&)
```
if (equipmentData?.Name == "Outlawed Works") {
    equipmentData.statEntries.statEntries.First(s => s.StatData.Name == "Magic Power").entryValue = 420;
    equipmentData.rarity = RarityType.Common;
}
```

Beware that this list also contains Vestiges not used in the game! For a list of all Vestiges that are actually used, see the AllVestigeList LootListData. The dump is formatted in `DisplayName : GUID : UniqueName`. `@` means that the value was null.

```
Chart of Stars : S5Rh376L : Trinket_ForceS2BookSelection_Equip
Kwill Charm : jaDnKRBU : Usable_StarterTeleport_Equip
Incendiary Explosive : j23dQ8fb : Usable_FireGrenade_Uncommon
Decrement Movement : gfI4nD0P : DecrementMovement_Equip
Increment Movement : s61qOw3F : IncrementMovement_Usable_Equip
Uncertain Missile : mkcfl0GD : Usable_DamageRandomTarget_Legendary
Uncertain Missile : j1a5j5C8 : Usable_DamageRandomTarget_Rare
Kwill : V5CSmqLL : PrologueKwill
Tattered Uniform : tItceSah : C01_StarterArmor
Tattered Armor : MlLVMJVj : C02_StarterArmor
Tattered Armor : aMFs0Rqb : C03_StarterArmor
Weaver Cloak : cEfhALDV : C04_StarterArmor
Weaver Cloak : ISFu6FVT : C05_StarterArmor
Deep Space 9 : RjTfaNEd : C06_StarterArmor
Hair1 : DPc0RRdK : HelmetHair001
Hair2 : 8uWj7m7h : HelmetHair002
Hair3 : CDLTo4sG : HelmetHair003
Hair4 : zPDFNlHA : HelmetHair004
Hair5 : m66Yz6r0 : HelmetHair005
Hair6 : vlslfLbW : HelmetHair006
Hair7 : 0xOrO97D : HelmetHair007
Hair8 : pFSsOAKp : HelmetHair008
Hair9 : s8KKsBAE : HelmetHair009
Hair10 : 3nvCm55E : HelmetHair010
Hair11 : S42NtxRA : HelmetHair011
Hair12 : h0SKMzQg : HelmetHair012
Hair13 : aSBdIMPY : HelmetHair013
Hair14 : C2tfXJPg : HelmetHair014
Hair15 : BjIJby9H : HelmetHair015
Hair16 : npKAA4sn : HelmetHair016
Hair17 : YORSVlta : HelmetHair017
Hair18 : INJyGxw1 : HelmetHair018
Hair19 : 52dLzLf9 : HelmetHair019
Hair20 : yRIBHrsy : HelmetHair020
Hair21 : zu5yEO05 : HelmetHair021
Hair22 : lP0z7MvM : HelmetHair022
Hair23 : RReQ303o : HelmetHair023
Hair24 : KUBGw5ha : HelmetHair024
Hair25 : NyDH3d1o : HelmetHair025
Hair26 : FPXc1xK7 : HelmetHair026
Hair27 : FWult6QA : HelmetHair027
Brain Tuna : xNzBAlc0 : Fish_CostReductionPerTurn
Oozing Jelly : PkRuSD7h : Fish_CritChanceAndPoison
Lucky Horseshoe Crab : IpuovIdO : Fish_DodgeGainCrit
Crimson Kwillfish : OKg3QYHf : Fish_ExtraDamage
Prickly Puffer : fwowJYDo : Fish_HexShatterOnBeingHit
Bluespined Cod : cXV08z1t : Fish_ManaPool
Helmet Crab : 2VpmWcBn : Fish_ShieldPerTurn
Plated Key : wQDeIGWw : BasicKey
Carver's Chisel : byLnfWRQ : Chisel
Fishing Pole : YSKhNXWQ : FishingPole
Jade Key : o3bfjObG : JadeKey
Jade Key : hwyYMjVE : MajesticVaultKey
Gardener's Shears : 6Hbxqn5J : Shears
Health Potion : 7mIWsUwG : SmallHealthPotion
Mercurial Elixir : rPbdWYxS : Potion_Common_Cooldown
Flask of Inspiration : hawAOM2R : Potion_Common_CostReductionRandom
Barrier Potion : tmxzKlFc : Potion_Common_Shield
Elemental Ale : HRyJGapT : Potion_Epic_FrostbiteBurn
Bloodthirst Blend : X6R1qDzl : Potion_Epic_HealOnBeingHit
Heat Seeker Potion : 00KfyWM6 : Potion_Epic_Marked
Tempest Bottle : LrtsESHx : Potion_Epic_Smite
Genie in a Bottle : omH1VOru : Potion_Legendary_Genie
Flask of Serendipity : TMenOoz8 : Potion_Rare_CostReductionAll
Potion of Wisps : JyrF5oPp : Potion_Rare_Evasive
Unstable Brew : IsMo6nl3 : Potion_Rare_PowerIntoDamageReduction
Vengeful Infusion : GEFuNJof : Potion_Rare_ShieldSpikes
Disintegration Oil : MvQbW9uc : Potion_Uncommon_HexShatter
Potion of Power : PQ1m12h2 : Potion_Uncommon_Power
Worn Millstone : SEpQUEvl : VestigeAll_Common_UndroppableDoesNothing_Equip
All Will's Barred : hvqyHSNz : VestigeAll_Rare_GoldOnMana_Equip
Inkbound Renewal : YcSjctIa : VestigeAll_HealOnHitting_Equip
Elemental Materializer : Tkc9bMSM : VestigeAll_Rare_MagicOnKill_Equip
Rolling Stone Charm : dnMDqgSW : VestigeAll_MoreDamageEachAction_Equip
Reactive Pauldrons : NlYYpmmt : VestigeAll_Epic_ReactivePauldrons_Equip
Lazarus' Wheel of Elements : wCnvMAg6 : VestigeAll_WheelofElements_Equip
Pheonix Flames : ex0RK50A : VestigeC01_PheonixFlames_Equip
Laid Rope : UeQK5YSe : VestigeC04_LaidRope_Equip
Living Strands : rtyW6OPK : VestigeC04_LivingStrands_Equip
Squeezing Threads : aTdnUrbu : VestigeC04_SqueezingThreads_Equip
Kinetic Converter : lUyNUVAB : VestigeC05_KineticConversion_Equip
Sacred Sunderer : x3dgsjUm : VestigeAll_Epic_SmiteDamage_Equip
Port-a-Hole : 4zEnNlzf : VestigeAll_Uncommon_Teleport_Equip
Mossed Spyglass : WkJrUloy : VestigeAll_Common_AddMarked_Equip
Brambled Dolos : seqAsdb5 : VestigeAll_Common_BleedOnBeingHit_Equip
Braced Belt : llrS43JD : VestigeAll_Common_Braced_Equip
Decayed Binding : M9VkHg4L : VestigeAll_Common_BuffThenDebuff_Equip
Burnital Gauntlets : huUveHv8 : VestigeAll_Common_BurnOnBeingHit_Equip
Liar's Dice : VXyVpGsa : VestigeAll_Common_ChanceAP_Equip
Voice of Fortunes : t619rjVI : VestigeAll_Common_ChanceMana_Equip
Unstable Effigy : fQwjjKck : VestigeAll_Common_DamageOnOrb_Equip
Elusive Whisper : 53kE8vsM : VestigeAll_Common_Evasive_Equip
Frosted Halfcharm : 4lrGsBQz : VestigeAll_Common_FrostbiteOnStart_Equip
Whittling Mitts : oBcPyRaz : VestigeAll_Common_FrostbiteOnTurn_Equip
Coin of Shadow : omCvgYY7 : VestigeAll_Common_KwillingOnCombat_Equip
Tarnished Treasure : 9YPlgRO0 : VestigeAll_Common_MagicalOnCD_Equip
Future-Willer : mVboesFs : VestigeAll_Common_ManaOnFirstTurn_Equip
Training Weights : SqjSovYc : VestigeAll_Common_PhysicalOnCombatEnd_Equip
Stationgrade Klaxon : E0OohPl7 : VestigeAll_Common_PhysicalOnTurn_Equip
Poison Thorn : C6yeNeHM : VestigeAll_Common_Poisonous_Equip
Silenced Metronome : 5D3WTCWm : VestigeAll_Common_QuietMetronome_Equip
Cultivated Harmonies : aNfQFBhq : VestigeAll_Common_RandomAbilityDiscount_Equip
Frozen Finger : QcB3NNC8 : VestigeAll_Common_RandomCDDiscount_Equip
Scattered Samples : 0RXbYOtR : VestigeAll_Common_ShatteredWillOnCrit_Equip
The Lion's Share : fvbPYbSv : VestigeAll_Common_ShatteredWillOnDeath_Equip
Misting Bells : 9GPJNgUr : VestigeAll_Common_ShieldOnOrb_Equip
Rosy Thorn : OXOcUotL : VestigeAll_Common_Spiked_Equip
Stroke of Genius : jMnAMKSS : VestigeAll_Common_StartingMP_Equip
Steady Tortoise : BX8kseKq : VestigeAll_Common_SteadyTortoise_Equip
KG's Cage : 7c9xjwst : VestigeAll_Common_StunRandom_Equip
Verdant Seed : jK0w1eXy : VestigeAll_Common_VerdantSeed_Equip
Inkneedle Compass : rTBXHJKn : VestigeAll_Common_CritChanceDamage_Equip
Outlawed Works : CXaabukG : VestigeAll_Common_MagicDamage_Equip
Misery's Whip : 9DQnCCjt : VestigeAll_Uncommon_BleedOnHit_Equip
The Orbulucum : 7Ddxza2l : VestigeAll_Uncommon_BuffOnOrb_Equip
Bead of Flame : QxHyljEK : VestigeAll_Uncommon_BurnOnOrb_Equip
Swift Hare : 3DB3rS58 : VestigeAll_Uncommon_ChanceCD_Equip
Shining Circlet : tDqbhkMf : VestigeAll_Uncommon_CooldownOnOrb_Equip
Boiling Muck : x1cE9jUE : VestigeAll_Uncommon_CritCD_Equip
Twin Fangs : 5Q9DTk9l : VestigeAll_Uncommon_CritChanceBuild_Equip
Braided Acacia : 1daxEdaH : VestigeAll_Uncommon_DamageOnBeingHit_Equip
Shadow Shroud : B3J9S8tF : VestigeAll_Uncommon_DamageOnDodge_Equip
Unstable Circuitry : 4RBoqBIP : VestigeAll_Uncommon_DamageOnShield_Equip
Tracker’s Cleats : 4Kz9jeRa : VestigeAll_Uncommon_DodgeOnMove_Equip
Flamey-o : XkyrbLOy : VestigeAll_Uncommon_Flameo_Equip
Gossamer Dream : Nb2bywzr : VestigeAll_Uncommon_FragileMP_Equip
Frozen Heart : V8TddWa7 : VestigeAll_Uncommon_FrostbiteOnBeingHit_Equip
Bead of Ice : p4KFem6b : VestigeAll_Uncommon_FrostbiteOnOrb_Equip
Golden Egg : L2P8RJlq : VestigeAll_Uncommon_GoldOnBeingHit_Equip
Cheesecards : TgrokX77 : VestigeAll_Uncommon_GoldOnCrit_Equip
Whispered Invitation : SVa28qsr : VestigeAll_Uncommon_HealOnDodge_Equip
Tiny Heartstone : Xb6UrNRk : VestigeAll_Uncommon_HealOnTurn_Equip
Harmonizing Whistle  : y0TI07gw : VestigeAll_Uncommon_MagicAndPhysical_Equip
Parsimonious Power Source : BABQB0cN : VestigeAll_Uncommon_ManaIfZeroPower_Equip
Shadowbook : dfRnQmyI : VestigeAll_Uncommon_ManaOnCombatStart_Equip
Seatrickle : TAMyVN7z : VestigeAll_Uncommon_ManaOnEnemyDeath_Equip
Herald's Sandals : lsNP17jJ : VestigeAll_Uncommon_MoveCDs_Equip
Deceitful Runes : wX2QCSto : VestigeAll_Uncommon_OnHitHex_Equip
Shattered Crown : 9R0bWyYk : VestigeAll_Uncommon_OnHitShatter_Equip
Powder Monkey’s Stockpile : frhfHqEX : VestigeAll_Uncommon_PhysicalOnCD_Equip
Vowmark : pl89Gtok : VestigeAll_Uncommon_PhysicalOnHealthMax_Equip
Survivor Bonsai : r78dXLbJ : VestigeAll_Uncommon_PhysicalOnHPLost_Equip
Softened Wispit : TDA9pImy : VestigeAll_Uncommon_PhysicalOnTurn_Equip
Traitor's Dagger : hKyB19Bc : VestigeAll_Uncommon_PoisonOnCrit_Equip
Bead of Ivy : ygv9SdRw : VestigeAll_Uncommon_PoisonOnOrb_Equip
Alchemist's Toolbelt : 78aKQQTA : VestigeAll_Uncommon_PotionOnEnd_Equip
Counterassistance : KM9ugFCf : VestigeAll_Uncommon_PreciseOnDodge_Equip
Stonemind : BDwRRqJH : VestigeAll_Uncommon_RecursiveRing_Equip
Fleece of Gold : ucjNpejP : VestigeAll_Uncommon_ShieldBonusOnShield_Equip
Pulsar Belt : VCmxOAsR : VestigeAll_Uncommon_ShieldDamage_Equip
Steel-brella : bfo0rRlR : VestigeAll_Uncommon_ShieldPhysical_Equip
Cloak of the Conspirator : DcadYWkD : VestigeAll_Uncommon_SneakAttack_Equip
Bead of Metal : UBx00YY4 : VestigeAll_Uncommon_SpikedOnOrb_Equip
Barbed Bones : WnDmM05p : VestigeAll_Uncommon_SpikedOnStart_Equip
Rotting Calzone : SgjKTsSr : VestigeAll_Uncommon_StunOnOrb_Equip
Uelima's Whetstone : jNpucWmJ : VestigeAll_Uncommon_UelimasWhetstone
Verdant Sprout : JfPkgGPX : VestigeAll_Uncommon_VerdantSprout_Equip
Worm Trophy : apyJX7Xf : VestigeC01_Uncommon_HeatStarter_Equip
Shuriken Pouch : j906WCeU : VestigeC02_Uncommon_ShurikenPouch_Equip
Scrying Table : txuYcNeK : VestigeC03_Uncommon_PsionicCharge_Equip
Laid Rope : ONl074Bk : VestigeC04_Uncommon_ThreadShield_Equip
Ruhnstone Sled : rtRBQNQH : VestigeC05_Uncommon_MomentumPerTurn_Equip
DARVe Replicator : AXCN4RRW : VestigeC07_Uncommon_DronePerTurn_Equip
Burden of Wisdom : 4SvApnPY : VestigeAll_Uncommon_CostlyMana_Equip
Kwill Charm : Se5GTa3M : VestigeAll_Uncommon_HeartCharm_Equip
Kwilling Catcher : VVpNyzfA : VestigeAll_Uncommon_MoreKwillings_Equip
Token of Regret : Ir1sal6T : VestigeAll_Uncommon_TokenOfRegret_Equip
Spear of the Gods : gdT5NT8E : VestigeAll_Uncommon_WalkingBoots_Equip
Scorched Request : gOGu3o9j : VestigeAll_Rare_APFirstCast_Equip
Pocketwatch of Alacrity : g02Sh8u2 : VestigeAll_Rare_APOnCombatEnd_Equip
Chalice of Champions : XQWPesCP : VestigeAll_Rare_APOnConsume_Equip
Golden Sails : B1l0d27L : VestigeAll_Rare_APOnMaxHealth_Equip
Pressurization Tank : SgK5IfoP : VestigeAll_Rare_BuffOnHealth_Equip
Frostfire Ember : 3VbwmRGg : VestigeAll_Rare_BurnOnFrostbite_Equip
Acknowledgement of Exemption : MuwalM72 : VestigeAll_Rare_CDFirstTurn_Equip
Blooming Uhn : gnnCXSKR : VestigeAll_Rare_ChanceDamage_Equip
Study of Windsong : lc7lF8h4 : VestigeAll_Rare_ChanceMarked_Equip
Shocking Corecap : ShhNHcmS : VestigeAll_Rare_CritToStun_Equip
Fryjda's Mistake : 2cWS93q4 : VestigeAll_Rare_DamageOrb_Equip
Thantalope's Tuft : RJCIRAVO : VestigeAll_Rare_DiscountsOnDodge_Equip
Primeval Clay : noTts66p : VestigeAll_Rare_DoubleFirstTurn_Equip
Ermong's Egg : f8Hpoo1Y : VestigeAll_Rare_ErmongsEgg_Equip
Flaming Fist : 4jjlMb7m : VestigeAll_Rare_FireOnHit_Equip
Stoneblossom : 3txqYKuy : VestigeAll_Rare_GarnetKeystone_Equip
Glass Cannon : JNgK4pYA : VestigeAll_Rare_GlassCannon_Equip
Nydas' Golden Touch : SkBvSdrP : VestigeAll_Rare_GoldOnConsume_Equip
Box of Truffles : HBFq92RR : VestigeAll_Rare_GoldOnEnemyDeath_Equip
Pendant of the Weaver : fvlR1uje : VestigeAll_Rare_GrenalasPendant_Equip
Faulty Flask : flTIaRCU : VestigeAll_Rare_HealOnBeingHit_Equip
Teeth on a String : 58HDdBo5 : VestigeAll_Rare_HealOnEnemyDeath_Equip
Health Stimulant : jjazl9yh : VestigeAll_Rare_HealOnHit_Equip
Scalding Halfcharm : kMzqX3Rh : VestigeAll_Rare_InspirationOfFlame_Equip
Heavenly Eclipse : REFGlRMH : VestigeAll_Rare_MagicAndPhysical_Equip
All Will's Barred : el8Hah8n : VestigeAll_Rare_ManaOnCrit_Equip
Ringleader’s Hat : t3tp8Hwp : VestigeAll_Rare_ManaOnShieldDeplete_Equip
Death's Scythe : Q580J5CJ : VestigeAll_Rare_MaxHPOnKill_Equip
Mobius Vine : 97U53Wxh : VestigeAll_Rare_MaxHPPerCombat_Equip
Amulet of Floral Transposition : wwSAg7ST : VestigeAll_Rare_OnDodgeBoost_Equip
Uhnic Charge : dylt8F7L : VestigeAll_Rare_OrbBuff_Equip
Bounty Hunter's Pistol : SvJLVvkS : VestigeAll_Rare_Overkill_Equip
Harbinger's Trophy : exeRJkCW : VestigeAll_Rare_PhysicalOnOverkill_Equip
Inkley Map : 7xo0HIKl : VestigeAll_Rare_PowerPerMana_Equip
Stone Pitchpipe : 1NQDSNgG : VestigeAll_Rare_RandomAbilityDiscount_Equip
Counselor's Ledger : nrgDkWD9 : VestigeAll_Rare_ReductionOnUse_Equip
Withered Tracks : OWmfpWRe : VestigeAll_Rare_RootImmune_Equip
Defense Matrix : V97DggGp : VestigeAll_Rare_ShieldOnHealthHalf_Equip
Hammer of the Broken Rail : 3cz753Io : VestigeAll_Rare_ShieldOnHit_Equip
Thunderstruck Bell : D6ghQPkJ : VestigeAll_Rare_ShockedOnTurnStart_Equip
Mossmother’s Embrace : e2RAXQR5 : VestigeAll_Rare_Slippery_Equip
The Tempest's Wrath : xwpvTWxH : VestigeAll_Rare_SmiteAll_Equip
Malfunctioning Multitool : 1gTrQWXH : VestigeAll_Rare_SmiteOnCrit_Equip
Swindler's Getaway : e1bw44d5 : VestigeAll_Rare_SpikedPerDodge_Equip
Frozen Statue : vJ9ux19N : VestigeAll_Rare_StunOnFrostbite_Equip
Unearthed Relic : vkYpgRcr : VestigeAll_Rare_UnearthedRelic_Equip
Verdant Blossom : drJ3Xnn8 : VestigeAll_Rare_VerdantSeedling_Equip
Wit’s Bloodboiler : KA8Xf44M : VestigeAll_Rare_VigorOnBleed_Equip
Miner's Gloves : CBfJ7PKS : VestigeC01_Rare_MinerGloves_Equip
Retractokin : atTv1SyQ : VestigeC02_Rare_LeftoverShuriken_Equip
Chilling Presence : qlhOrf0D : VestigeC03_Rare_FrostAura_Equip
Faded Mandala : 0vInzhp0 : VestigeC04_PassiveWeaving_Equip
Stonecutter’s Tools : W1QdpOKK : VestigeC05_Rare_MomentumStart_Equip
Quandary Machine
 : zYaKkHRb : VestigeC07_Rare_IncreaseDroneDamage_Equip
Dun’s Head : OyUqKHmK : VestigeAll_Rare_Crit_Equip
Crystalarium : wt0GREff : VestigeAll_Rare_Crystalarium_Equip
Burning Heart : r9rIQFxu : VestigeAll_Rare_Fire_Equip
Ink Flat : 66bgIEV9 : VestigeAll_Rare_Mana_Equip
Poisoned Heart : OsY208lj : VestigeAll_Rare_Poison_Equip
The Sovereign’s Flag : NYkKBKou : VestigeAll_Rare_StunnedDamage_Equip
Marbled Cuffs : l5hXyFs7 : VestigeAll_Rare_WeightOfStone_Equip
Tea for Two : HEsPzGnn : VestigeAll_Epic_AllyHeal_Equip
Blessed Brickstones : 6z5mtEhm : VestigeAll_Epic_APPerTurn_Equip
Brand of the Frostshade : GqkEXKvH : VestigeAll_Epic_BurnDamageOnBurn_Equip
Paradigm Shift : 8BE1xwNx : VestigeAll_Epic_CDPerBinding_Equip
Inkritto : 37gBGQ0p : VestigeAll_Epic_CritCD_Equip
Dice of Fates : yyxTLlM3 : VestigeAll_Epic_D20_Equip
Pile of Tiles : yEjEf8zM : VestigeAll_Epic_DamageRandom_Equip
The Uhnstave : ISud9xnx : VestigeAll_Epic_DamageReduction_Equip
Bottled Whirlwind : zoXEduhs : VestigeAll_Epic_EvasiveOnTurn_Equip
Tongue of the Frozen Flame  : nGS7C5AR : VestigeAll_Epic_FrostbiteOnBurn_Equip
Special-Issue Stabilizer : ITN1W6SC : VestigeAll_Epic_FrostbiteProc_Equip
Crafted Siphons : L2IE6AHp : VestigeAll_Epic_APOnEnemyDefeat_Equip
Controlled Explosives : kMS9CGsV : VestigeAll_Epic_ImpactExplosives_Equip
Karnivol Kandy : LbNKAION : VestigeAll_Epic_KarnivolKandy_Equip
Miser's Purse : IWOyBK5x : VestigeAll_Epic_MisersPurse_Equip
Archaic Innards : XMCFhB2D : VestigeAll_Epic_MoveOnFirstTurn_Equip
Roots of Reprieve : a0PEFegF : VestigeAll_Epic_OnKillReducePhysicalCosts_Equip
Leaky Pen : LjD5DAqf : VestigeAll_Epic_OrbSpawn_Equip
Bone Calcifier : RgegKPK8 : VestigeAll_Epic_PhysicalOnBeingHit_Equip
Shaheen's Shimmering Shadow : KLJlEsFC : VestigeAll_Epic_ShaheenShadow_Equip
Malformed Tracing : PXsXG31K : VestigeAll_Epic_ShatteredWillOnCast_Equip
Forged Lightning Bolts : tPuR9vJT : VestigeAll_Epic_SmiteAgain_Equip
Armored Porcupine : Djv18J0x : VestigeAll_Epic_SpikedOnShield_Equip
Magma Metal : 7zM6ePvY : VestigeC01_Epic_BurnHeat_Equip
The Tracker’s Contract : tDsca3Em : VestigeC02_Epic_ShurikenPouch_Equip
Seer's Premonition : wkTdmr6R : VestigeC03_Epic_MarkingAura_Equip
Strings of Fate : zREuqMVR : VestigeC04_Epic_ThreadDamage_Equip
The Last Pillar : K5DWlEWC : VestigeC05_Epic_APPerMomentum_Equip
Captain’s Ciphers : EKN3dBet : VestigeC07_Epic_BuffMissionLeader_Equip
Heart of the Last Lifeless : JWoyM2oq : VestigeAll_Legendary_APOnMaxHP_Equip
Conduit of Hybridized Ages : JI8baRwf : VestigeAll_Legendary_APOrb_Equip
Mumzy's Money Machine : rr1osA4u : VestigeAll_Legendary_APPerGold_Equip
Wolo's Bloodletter : uDsTNvn1 : VestigeAll_Legendary_Bloodletter_Equip
Disassembly Prototype : CybW1AR3 : VestigeAll_Legendary_CombinatoricGate_Equip
Vulkus' Bond Enhancer : JUkmHlrz : VestigeAll_Legendary_ConserveWill_Equip
Aspect of Ash-Alun : cSOQAHWJ : VestigeAll_Legendary_CriticalAspect_Equip
Baelor's Tongue : gAGhAQPO : VestigeAll_Legendary_DamageOnCrit_Equip
Refractory : CXFFhtuI : VestigeAll_Legendary_DamageOnHit_Equip
The Trickster's Hook : PaGYS89o : VestigeAll_Legendary_Dodge_Equip
Contrition of Allyra : SSRpGcKb : VestigeAll_Legendary_DoubleShield_Equip
Needle of Endless Duplication : j9An7ba3 : VestigeAll_Legendary_DoubleSpiked_Equip
Infernal Cascade : BRdwTp28 : VestigeAll_Legendary_Infernal_Equip
Sparking Battery Coil : k8VbcIas : VestigeAll_Legendary_ManaOnAction_Equip
Ink Tap : GeMFuoBy : VestigeAll_Legendary_ManaSapper_Equip
Nim's Oath : DBJk1U7y : VestigeAll_Legendary_NimsOath_Equip
Ohmic Orb Walkers : IErCsrr3 : VestigeAll_Legendary_OhmicOrbWalkers_Equip
Window to Eternal Longing : wPKslpHa : VestigeAll_Legendary_PhysicalOnHeal_Equip
Byron The Talking Book : Xj8ShuSl : VestigeAll_Legendary_PosessedItem_Equip
Predator's Quintessence : Y18B75ww : VestigeAll_Legendary_PredatorsQuintessence_Equip
Gavel of the Dam : jthsGHgM : VestigeAll_Legendary_ShatteredWillOnHit_Equip
Prime Essentium : m36s619B : VestigeAll_Legendary_ShieldOnDamage_Equip
The Zephyrion : 5bE8tuID : VestigeAll_Legendary_ShockedOnHit_Equip
Taetra Twin : tFl8jkpD : VestigeAll_Legendary_TaetraTwin_Equip
The Clepsydranium : aLoEMtQu : VestigeAll_Legendary_TheClepsydranium_Equip
The Mirrorspire Pact : fBWwTTov : VestigeAll_Legendary_WhisperedPact_Equip
The Fountain of Creation : lKqBgTL1 : VestigeAll_Legendary_WillOnCD_Equip
Sybil the Lava Lizard : S8tT2G8e : VestigeC01_Legendary_HeatMax_Equip
The Emerald Leaf : N6zGAylf : VestigeC02_Legendary_Stealth_Equip
The Seer Shards : fWVsDXXG : VestigeC03_Legendary_APPerAura_Equip
Loom of the Lost Artisan : NugXS8Gm : VestigeC04_WebOfControl_Equip
The Stonesteel Boulder : uvCNMQBd : VestigeC05_TemperedMetal_Equip
The Allysian Glaciator : GAXn5WEG : VestigeC07_Legendary_DamageOnFrostbiteDroneHit_Equip
Wit’s Book of Magic : rTeM1l8v : VestigeAll_Legendary_DraftedCD_Equip
@ : H3RLp6bz : VestigeAll_InklingsLife_Equip
Inklings Protection : Gh3fa4SJ : VestigeAll_InklingsProtection_Equip
@ : gsVfkGdh : VestigeAll_InklingsRegret_Equip
Crazy Coolness : v8B3xuQI : Sycophant_ReduceAllCooldown_Potion
Unintentional Cheapness : 2TBKKRtK : Sycophant_ReduceAllCost_Potion
@ : yhxpEqxu : VestigeTraveler_KwillingNet
@ : A1lDJzID : VestigeTraveler_MagnifyingGlass
"Troll Heart Made of Glass" : bznUh9SL : Troll_ExtraMaxHealth
@ : kudI58dI : Troll_ExtraPhysicalPower_Equip
Flimsy Hammer : rjvQ0j36 : CoreBinding_C01_Common_Starter
Smasher Hammer : BvtVng7V : T1EpicHammer
Smashing Hammer : YcfyPMn2 : T1RareHammerBalanced
Charred Hammer : GQTaaskf : T1UncommonHammerFavorRed
Smashing Hammer : MAxWqI0j : T1UncommonHammerFavorYellow
Smasher Hammerr : n0FeceMj : T1_Hammer_Epic_V1
Smasher Hammerrr : 86KzGHYg : T1_Hammer_Epic_V2
Smasher Hammerrrr : 2zTBXyTO : T1_Hammer_Epic_V3
Smasher Hammerrrrrr : dErCt7Dm : T1_Hammer_Epic_V4
Steel Glaive : 9ryJPIxq : CommonGlaive
Rusted Steel : DCPtxU3u : StarterGlaive
Rickety Spool : s5NTb1Ja : Spool_Starter
Binding of Potency : kkAvvBwd : CoreBinding_C04_Uncommon_BindingOfPotency
Binding of Entwining : HI8v7w4a : CoreBinding_C04_Rare_BindingOfEntwining
Binding of Infusion : hRjFkPlG : CoreBinding_C04_Epic_BindingOfInfusion
Binding of the Artisan : aJszSTdN : CoreBinding_C04_Legendary_BindingOfTheArtisan
Rusted Steel : 0dMkLV5S : StarterShields
Binding of Expansion : 60UjItSx : CoreBinding_C05_Rare_BindingOfExpansion
Binding of Belligerence : fT1Y5fQf : CoreBinding_C05_Epic_BindingOfBelligerence
Binding of Impenetrability : UdLpqgN3 : CoreBinding_C05_Legendary_BindingOfImpenetrability
Increment Movement : bVJEbLwD : IncrementMovement_Equip
Spawn Friendly Unit : q1NasQb7 : SpawnFriendlyUnit_Equip
Binding of Size : 1sfvWNf8 : CoreBinding_C01_Uncommon_BindingOfSize
Binding of Weight : zSS02ylP : CoreBinding_C01_Rare_BindingOfWeight
Binding of Aggression : vV0mAJsK : CoreBinding_C01_Legendary_BindingOfAggression
@ : KzLrnM97 : CoreBinding_C01_Epic_BindingOfMining_WIP
Binding of Destruction : C7udRcsA : CoreBinding_C01_Legendary_BindingOfDestruction
Binding Of Marking : p7MmjPYJ : CoreBinding_C02_Uncommon_BindingOfMarking
Binding Of Sharpness : MT2QwCXK : CoreBinding_C02_Rare_BindingOfSharpness
Binding of Sharpshooting : WOszlkAB : CoreBinding_C02_Uncommon_BindingOfSharpshooting
@ : Hswc2qPN : CoreBinding_C02_Legendary_BindingOfLethality
Binding of Steel : bAgXW5Dp : CoreBinding_C05_Uncommon_BindingOfSteel
```

## LootListData
This is a List of Pairs of EquipmentData and an int which decides the weight/change of said Equipment in that list. Adding/Removing a pair (called LootTicket) will let Equipment appear/disappear from selections, drafts, ... . Change the integer will change the chance at which certain Equipment Appears.

```
Event_Keymaker_KeyPile_LootList : IflG2bLd
Treasurepot_GainRunCurrency_LootList : LN6xEULX
SycophantVestigeList : XtxOcsTt
TravelerVestigeList : EejIeuoN
TrollVestigeList : y3FHx1PC
ItemDraft_SentientInkling_LootList : RP8YBtRE
Pilfer_All_Vestige_LootList : dA8sk7tj
Pilfer_Consumable_LootList : 3KzkdbeX
Pilfer_LootList : FV6NMNjS
Pilfer_LootList_NotGuaranteed : 2vUbuNHB
Pilfer_WorldItems_LootList : oIwl50Mx
GoldCurrency1 : ponI9V8s
GoldCurrency2 : 9KjvyQyw
GoldCurrency3 : whJlDyKf
GoldCurrency4 : ah73zN0E
GoldCurrency_NotGuaranteed : 6XkvWA0F
HealingItemBasic : Q8RlAoKU
RunCurrencyBasic : r6VYw6rW
RunCurrencyHighValue : 4Y4wCXDW
RunCurrencyOnly1X : ELm2UXD4
RunCurrencyOnly2X : qUOsWOII
RunCurrencyOnly4X : R08jbqL6
RunCurrency_HighNotGuaranteed : PItF1NLF
RunCurrency_NotGuaranteed : NzJmWwwX
DestructibleBasic : Rr8DmkgV
DestructibleBasic2nd : aRlp392v
DestructibleBasic3rd : 1JTmkajl
DestructibleBasicNotGuaranteed : SFDauUBL
DestructibleEquipmentChanceList : ngfGqA60
DestructibleExtraHealingLowUnrankedOnly : r68IA4mt
AllClassVestigeList : LGBrNDJu
AllEquipmentList : SATx0CNY
AllVestigeList : QAgrXo76
AllVestigeList_ClassVestigeHighWeight : H8uYIwdr
C01_MagmaMiner_WeaponList : EMSkGyEt
C02_Mosscloak_WeaponList : 0uIsLDjS
C04_Weaver_WeaponList : IlInh58L
C05_Obelisk_WeaponList : 2lBrUmrY
CommonAccessoryList : bTWu3Eqy
EpicAccessoryList : eaTq0mzN
LegendaryAccessoryList : HwxCGBrx
RareAccessoryList : A0DKVmzn
StarterArmorList : nV5BnvoG
StarterKwillList : Rqyj7p3b
StarterWeaponList : AKSmx9sd
UncommonAccessoryList : tbhhcTuI
WeaponList : 6yj2Acvo
AllFishList : BhXuVmxK
AllKeyList : rxpyO1SQ
BasicKeyOnly : B2141kRw
DestructibleSharedList : wLvWpwCw
FishingHoleList : rfwAtzFO
MemoryBlueprintsList : CBJot4tn
Potion_List : l88Maw6r
Potion_Rare+_List : Hr30EtTE
Potion_Starter_List : P0M6crP2
TaskQuillList : 0DbBquGN
TaskQuillList_HighChance : oJEFrAh9
TaskQuillList_LowChance : FnsYmHRg
TaskQuillList_MediumChance : CBSaGxQb
WorldItemList : O0OTMWII
WorldItemLowChanceList : o0o0l9kB
BonkUpgrade_Legendary_Mine_LootList : RBJLPBqg
BonkUpgrade_Legendary_Mine_LootList_NotGuaranteed : vp7gl6WL
LeapingStrike_Legendary_Excavate_LootList : qUB5Ylnw
LeapingStrike_Legendary_Excavate_LootList_NotGuaranteed : E5HdLHqU
```

## LootTableData
These contain different things, but the interesting one is that each contains random LootLists which provide a random drop item each. They might also Filter each LootListData by a certain rarity.

```
SeaBreach_Interactable_LootTable : Mm1MmAgm
Event_BloodMerchant_Totem_Rare_LootTable : A6HESHqO
Event_BloodMerchant_Totem_RunGold_LootTable : BGsRkVua
Event_DelayedGratification_LegendaryFontCountdown_LootTable : 1kPxEMfj
Event_DelayedGratification_RareFontCountdown_LootTable : QWo4QQm0
Event_Gambling_LootTable : kW2HubCT
Event_Handcrafted_GetEpic_LootTable : shWFAnbp
Event_Handcrafted_GetRare_LootTable : BPPTHV8p
Event_Handcrafted_GetUncommon_LootTable : FhFHYmlH
Event_Keymaker_KeyPile_LootTable : nLSAzJkd
Event_Keymaker_RandomKey_LootTable : melmk1dP
Event_Keymaker_RandomPotion_LootTable : khg9FcWw
Event_LoanShark_GainLargeKwillingsAndDebuff_LootTable : bnht4r1A
Event_LoanShark_GainSmallKwillings_LootTable : 3QkT99N5
Event_LoanShark_PayKwillingsGainBuff_LootTable : 42DjAwNr
Event_Lucky_BigRewardNoLuck_LootTable : cnRwmDOn
Event_Lucky_MidRewardLowLuck_LootTable : 5PAMQusN
Event_RandomReroll_GetReroll_LootTable : zn3hIwrv
Mutator_DraftsAreRandomDrops_CommonDropTable : b6S3rDKx
Mutator_DraftsAreRandomDrops_EpicDropTable : VFJ5OsLO
Mutator_DraftsAreRandomDrops_LegendaryDropTable : tzRVFIXf
Mutator_DraftsAreRandomDrops_RareDropTable : 4Y9GRJgV
Mutator_DraftsAreRandomDrops_UncommonDropTable : g1wetXsV
Treasurepot_GainRunCurrency_Death_T1_LootTable : L4A7Nqfm
Treasurepot_GainRunCurrency_Death_T2_LootTable : dLxbaNBo
Treasurepot_GainRunCurrency_Increment_T1_LootTable : 8DDTFzry
Treasurepot_GainRunCurrency_Increment_T2_LootTable : OOBJEotv
AbilityUpgradeDraft_Interactable_LootTable : l4JWTb1O
Heal_Interactable_LootTable : o2RAT7C2
MemoryDraft_Interactable_LootTable : T6NLLBup
Pilfer_All_Vestige_LootTable : WTgxKXGy
Pilfer_Base_LootTable : Dv42zHNL
Pilfer_Consumable_LootTable : HW1qT7gU
Pilfer_Medium_LootTable : dA9t4bvJ
Pilfer_Vestige_Epic_LootTable : PAOIuc7c
Pilfer_Vestige_Legendary_LootTable : b7ypqm7p
Pilfer_Vestige_Rare_LootTable : JTEGuq3g
Pilfer_Vestige_Uncommon_LootTable : nW9K7zxX
BaseQuestPackLootTableData : WO9H8Yod
Counselor_001_QuestPack_LootTableData : JheGH9oH
Spooler_001_QuestPack_LootTableData : x5YLqOCr
Stigmatist_001_QuestPack_LootTableData : shHO36Q8
Tinkerer_001_QuestPack_LootTableData : lJIOKcgu
OneGlyph_LootTable : 5dKgVCqY
SmallAmountRunCurrency_LootTable : baacmbsB
VerySmallAmountRunCurrency_LootTable : 9DRIxGnx
VerySmallAmountRunCurrency_VeryLowGlyphChance_LootTable : rbxp9rrU
FadingStoryRewardTable : rkscuuaK
Glyph_T1_RewardTable : QFDQAKD8
Glyph_T2_RewardTable : gYqkOP9U
GoldCurrencyRewardTable : Rhd2eARK
InkwellRewardTable : 0lsdWjIx
KwillingCage_T1_RewardTable : vwdIqpep
KwillingCage_T2_RewardTable : yFxAJcx3
BasicDestructible_Personal_LootTable : IkWWgO4U
BasicDestructible_Shared_LootTable : EprncCPg
HealingItemRewardTable : V6TGqbWk
MemoryBlueprintItemRewardTable : lQqpUkkR
Challenge_EncounterRewardTable : pLKYxKM3
MiniBoss_EncounterRewardTable : 7kGz3K7V
Segment1_EncounterRewardTable : KrcUdaXR
Segment2_EncounterRewardTable : 4MPqFW6K
Villain_Kraken_EncounterRewardTable : 3nQh9CqK
Villain_Raven_EncounterRewardTable : TbL8qvfP
Villain_Shadow_EncounterRewardTable : IFVMYAuQ
BloodMerchantRewardTable : nOum4sqc
KwillingField_RunCurrencyRewardTable : ebXbXenY
BloodMerchantLootTableData : gzhX6k0I
Chest_Prologue_Intro : 6cgeqj1Q
Prologue_Kwill : Dy87edvq
DEPRECATED_RunQuestRewardsS2 : Ot1KFkhV
DEPRECATED_RunQuestRewardsS3 : ufgPLSkO
RunQuestRewards_LootTable : jYPODDOW
FishingHole : mTWjkBsh
FishingHole_Seawell2 : Cwp2Q1b7
Atheneum3__Group1_LootTable : 5RYdrP3s
Atheneum2__Group_Ink1_LootTable : DKSHNb9r
WorldFragments2__Group_Ink1_LootTable : aEbrNAYR
WorldFragments2__Group_Ink2_LootTable : TyzVFyeS
TreasureChest_Segmentboss : QpJATlsJ
DefeatMiniboss_LootTable : 44c0SWEU
InkOrb_Boss : n0RNXEJS
InkOrb_KeyOnly : 4hVWXXSp
InkOrb_Segment2Boss : 5PEgzga5
InkOrb_Small : jkOSCnCp
PotionsConsumables : y3Wq2qLq
PotionsConsumables_Starter : bUeSJDdj
BossTreasureChest_Stage0 : E2YgUgvn
TreasureChest_Starter : 1N1uc1aB
ProvingGrounds_EquipmentVendor_Accessory_Epic : cDzK1Fhs
ProvingGrounds_EquipmentVendor_Accessory_Legendary : OTHLyygr
ProvingGrounds_EquipmentVendor_Accessory_Rare : LORCGbv4
ProvingGrounds_EquipmentVendor_Accessory_Uncommon : zLCO5srQ
ProvingGrounds_EquipmentVendor_Conduit_Epic : jODaMP5l
ProvingGrounds_EquipmentVendor_Conduit_Legendary : se1XXg7n
ProvingGrounds_EquipmentVendor_Conduit_Rare : GoEu9AbB
ProvingGrounds_EquipmentVendor_Inspiration_Epic : ftCwuLN1
ProvingGrounds_EquipmentVendor_Inspiration_Legendary : flQ9T41D
ProvingGrounds_EquipmentVendor_Inspiration_Rare : BwmAJBMr
ProvingGrounds_EquipmentVendor_Usable_Epic : Bqsymk7A
ProvingGrounds_EquipmentVendor_Usable_Legendary : ngd1unSQ
ProvingGrounds_EquipmentVendor_Usable_Rare : u6Dft14O
ProvingGrounds_EquipmentVendor_Weapon_Epic : nrY4norC
ProvingGrounds_EquipmentVendor_Weapon_Legendary : G619fcoX
ProvingGrounds_EquipmentVendor_Weapon_Rare : Cla7WsmV
C05_OB_Inscription_LootTableData : 4dJYcW1H
S2_Captive__100_Appendage_LootTableData : 7NI5eb77
S2_Captive__200_Appendage_LootTableData : 880e9PyF
S2_Captive__300_Appendage_LootTableData : 71nIN5Gd
S2_Explore__300_Leg_LootTableData : MgyCPvGR
Season1_010_Scribe_OpalSlab_LootTable : Q2OEBdjT
BonkUpgrade_Legendary_Mine_LootTable : hLqn3Woq
LeapingStrike_Legendary_Excavate_LootTable : 3SxBrUJP
SmashUpgrade_Legendary_Demolish_LootTable : 4IUnc4Og
C07_SC_Aspect_LootTableData : 46m0SLXa
C07_SC_Key_LootTableData : DCupbfgX
Gardener_030_Shears_RewardLootTable : 3KzMWVjV
VestigeAll_Rare_GoldOnConsume_LootTable : h9F46aAK
VestigeTraveler_KwillingNet_RunGold_LootTable : TycSw7Nt
```