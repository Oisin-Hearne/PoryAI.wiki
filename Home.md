# Modifying the PoryAI Config

By default, the program will start training in Self-Play mode looking for a locally hosted copy of [Showdown](https://github.com/smogon/pokemon-showdown/blob/master/server/README.md). If one is not present, it will fail.

- The **agents** array allows you to specify the fields for the agents connecting to Pokémon Showdown.
    - The **username** and **password** fields are for logging in. The password is unnecessary in offline mode.
    - The **opponent** and **challenger** fields are important for the self-play and expert modes. They determine the user to challenge/accept challenges from, and whether or not the designated agent will be the one to send challenges.
        - In self-play mode, set the opponent to the other agent. Set one challenger to true, and the other to false.
        - In expert mode, the opponent should be the username of the expert. Set challenger based on whether the expert will send or receive challenges.
    - The verbose field determines whether or not the agent will output the received rewards and turn data every turn. It is recommended that you enable one of the agents to be verbose, but not both.

- The **websocket** field can be modified with the official server's websocket, `wss://sim3.psim.us/showdown/websocket`. For the sake of the PS developers, do not run the self-play mode on the official server.

- The **uri** determines what login server to use. This is unnecessary for offline mode, and the main server's URI is present by default.

- The **format** field can be set to any valid format. It is gen9randombattle by default, as that was what was used for this project.

- The **mode** field can be updated between SELFPLAY, EXPERT, QUEUE and RANDOM.
    - In self-play mode, the agent battles against itself to learn the best ways to battle.
    - In expert mode, the agent continously challenges a given expert, which should accept challenges. Experts are used to create better strategies in the agent. An expert is not included, but pmariglia's [Foul Play](https://github.com/pmariglia/foul-play) was used previously.
    - In queue mode, the agent enters the ladder for the given format. This is used to measure how the agent performs against real players on the official PS server.
    - In random mode, the agent will select entirely randomly. Useful as a baseline for comparing results.

- The **offline** field determines whether to login without security measures. This is for locally hosted servers that are purely for testing. This will fail if attempting to log in to the official server. FALSE by default.

- The **iterations** field determines how many battles the agent should perform before stopping.

- The **lastModel** field determines what model and memory to load. It looks for these in /data/models/ and /data/memory respectively. If set to none or it can't be found, a model will not be loaded.
    - The included model_0 is the default, and was the most recently trained model vs the Expert.
    
- The **stateSize** field is the total number of fields in the sample state. If you add to the sample state, be sure to reflect that change here.
