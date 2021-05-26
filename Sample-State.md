``` {
        entities: {
              users: {
                  10: {
                      id: 10,
                      fname: "Wilford",
                      lname: "Brimley",
                      email: "Diabeetus@beetus.eetus"
                  },
                  20: {
                      id: 20,
                      fname: "Burt",
                      lname: "Reynolds",
                      email: "reverse_mortgage@badidea.noooo"
                  },
                  30: {
                      id: 30,
                      fname: "Sean",
                      lname: "Connery",
                      email: "becauseIshedshow@007.agent"
                  },
              },
              trails: {
                  12: {
                      id: 12,
                      name: "Blue Oak Trail",
                      description: "Blue Oak Trail is a 3.3 mile moderately trafficked loop trail located near Lafayette, California and is rated as moderate. The trail is primarily used for hiking, walking, running, and mountain biking. Dogs are also able to use this trail but must be kept on leash."
                      distance: 3.3,
                      elevationGain: 843,
                      routeType: "loop",
                      difficulty: "moderate",
                      parkId: 1
                    },
                  16: {
                      id: 16,
                      name: "Lafayette Ridge Trail",
                      description: "Lafayette Ridge Trail is a 6.6 mile out and back trail located near Lafayette, California that features beautiful wild flowers and is rated as moderate. The trail offers a number of activity options and is best used from September until May. Dogs are also able to use this trail",
                      distance: 6.7,
                      elevationGain: 1190,
                      routeType: "Loop",
                      difficulty: "moderate",
                      parkId: 1
                  },
                  18: {
                      id: 18,
                      name: "Fortynine Palms Oasis Trail",
                      summary: "Fortynine Palms Oasis Trail is a 3.1 mile heavily trafficked out and back trail located near Twentynine Palms, California that features beautiful wild flowers and is rated as difficult. The trail is primarily used for hiking and is best used from October until May.",
                      distance: 3.1,
                      elevationGain: 636,
                      routeType: "Out and back",
                      difficulty: "hard",
                      parkId: 2
            
                    },

              },  

              parks: {
                  1: {
                      id: 1,
                      name: "Briones Regional Park",
                      description: "With its rolling, grassy hills and secluded, shady canyons, Briones is a secret wilderness surrounded by many towns. Briones’ rolling hills are home to diverse flora and fauna and gorgeous wildflower displays in season. Park District naturalists occasionally conduct guided walks to view the park’s natural and historic features; check District website for more information.",
                      contact: " 1-888-327-2757",
                      acreage: 6117,
                      parkType: "Regional"
                  },
                  2:{
                      id: 2,
                      name: "Joshua Tree National Park",
                      description: "The park is made up of two distinct deserts: the higher Mojave Desert and the lower Colorado Desert. Each has its own ecosystem, whose characteristics are determined by their elevation. So you'll want to check out both. In total, there's over 3,000 kilometres of desert for you to explore.", 
                      contact: "760-367-5500",
                      acreage: 789,745,
                      parkType: "National"
                  },   
              },
              reviews:{
                  24:{
                      id: 24,
                      userId: 20,
                      trailId: 16
                      rating: 5,
                      date: 2021-05-24,
                      text:"It always amazes me that we have such an amazing open space so close to one of the largest cities in the country. One of the huge regional parks in the Bay Area that create a necklace of green around the urbanized area.",
                    },
              },
              photos:{
                  9:{
                      id: 9
                      userId: 20,
                      trailId: 16
                      caption: "his park epitomizes what is lovable about California. Open public spaces close to urban centers, the opportunity to be out in the nature after only a short drive from the buzzing crowds.",
                  },
              },
        },
        ui: {
            loading: true/false
        },
        errors: {
            session: ["Incorrect username or password"],
            reviewForm: ["Exceeded character limit"]
        },
        session: { currentUserId: 10 }
      
    }