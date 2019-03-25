
    {
       entities: { 
           users: {
              1: {
                 id: 1,
                 username: "<3_andrew_<3",
                 img_url: "/assets/user_default/1-.svg",
                 alias: {
                    1: { alias: "xXsk8ter_boiXx" },
                    2: { alias: "Andrew" }
                 }
              }
              2: {
                 id: 2,
                 username: "yung_man",
                 img_url: "/assets/user_default/4-.svg",
                 alias: {
                    1: { alias: "theres no need to feel down" }
                    2: { alias: "pick yourself off the ground" }
                 }
              }
              3: {
                 id: 3,
                 username: "_op_hax_; DROP TABLES",
                 img_url: "/assets/user_default/2-.svg",
                 alias: {
                    1: { alias: "authenticity_token" }
                    2: { alias: "brb = bad recursion brb" }
                 }
              }
           }
           server: {
              1: {
                 id: 1,
                 moderators: [1, 2, 3],
                 img_url: "/assets/server_default/1-.svg",
                 channels: [1, 2]
              }
           }
           channel: {
              1: {
                 id: 1,
                 channel_name: "gamerz",
                 img_url: "/assets/channel_default/3-.svg",
                 users: [1, 2]
                 messages: [1, 2]
              }
              2: {
                 id: 2,
                 channel_name: "channel_name",
                 img_url: "/assets/user_default/1-.svg",
                 users: [2, 3]
                 messages: [3, 4]
              }
           }
           messages: {
              1: {
                 id: 1,
                 user_id: 2,
                 body: "first!!!",
                 created_at: "2019-03-25 18:50:00",
                 updated_at: "2019-03-25 18:50:00"
              }
              2: {
                 id: 1,
                 user_id: 1,
                 body: "edited this one!!!",
                 created_at: "2019-03-25 18:50:00",
                 updated_at: "2019-03-25 19:35:16"
              }
              3: {
                 id: 1,
                 user_id: 3,
                 body: "ljljsljkadaj;adfsjkasdf;",
                 created_at: "2019-03-25 18:50:00",
                 updated_at: "2019-03-25 18:50:00"
              }
              4: {
                 id: 1,
                 user_id: 2,
                 body: "사랑해",
                 created_at: "2019-03-25 18:50:00",
                 updated_at: "2019-03-25 18:50:00"
              }
           }
       }
       ui: {
           loading: true/false,
           currentServer: 1
       }
       session: {
           id: 1
       }
       errors: {
           session: []
       }
    }



