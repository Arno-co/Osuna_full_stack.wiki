```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: 'Michael Jordan',
                email: 'mj@bulls.com'
            }.
            2: {
                id: 2,
                username: 'MCA',
                email: 'mca@beastieboys.com'
            },
            3: {
                id: 3,
                username: 'Captain',
                email: 'germain@donika.com'
            },
            4: {
                id: 4,
                username: 'Mike D',
                email: 'miked@beastieboys.com'
            },
            5: {
                id: 5,
                    username: 'Ad Rock',
                    email: 'adrock@beastieboys.com'
            },
            6: {
                id: 6,
                    username: 'Mousse',
                    email: 'greg@donika.com'
            }
        },
        projects: {
            1: {
                id: 1,
                title: 'Transatlantic',
                description: 'Get Donika ready for Quiberon - New York',
                project_owner_id: 3,
                start_date: 06/01/2020,
                end_date: 01/01/2030
            },
            2: {
                id: 2,
                title: 'Win the 7th',
                description: 'Make Bulls great again',
                project_owner_id: 1,
                start_date: 09/01/2020,
                end_date: 06/01/2021
            },
            3: {
                id: 3,
                title: 'Check Your Head II',
                description: 'Make this new album',
                project_owner_id: 2,
                start_date: 02/26/2020,
                end_date: 12/31/2020
            }
        },
        tasks: {
            1: {
                id: 1,
                title: 'Bring MCA back',
                description: 'We need him!',
                author_id: 5,
                project_id: 3,
                assignee_id: 4,
                end_date: 06/30/2020,
                milestone: true
            },
            2: {
                id: 2,
                title: 'Train Hard',
                description: 'Fly higher',
                author_id: 1,
                project_id: 2,
                assignee_id: 1,
                start_date: 02/26/2020,
                end_date: 03/31/2020,
                milestone: false
            },
            3: {
                id: 3,
                title: 'Train Harder',
                description: 'Fly longer',
                author_id: 1,
                project_id: 2,
                assignee_id: 1,
                start_date: 04/01/2020,
                end_date: 06/30/2020,
                milestone: false
            },
            4: {
                id: 4,
                title: 'New sails',
                description: 'Change Spinnaker',
                author_id: 3,
                project_id: 1,
                assignee_id: 3,
                start_date: 02/26/2020,
                milestone: true
            },
            5: {
                id: 4,
                title: 'Winch maintenance',
                description: 'Take apart, clean, lubricate and put back together all winches. Replace if too damaged',
                author_id: 3,
                project_id: 1,
                assignee_id: 6,
                start_date: 01/06/2020,
                end_date: 12/31/2021,
                milestone: false
            }
        },
        teams: {
            1:{
                project_id: 1,
                project_owner_id: 3,
                teammate_id: [3,6]
            },
            2: {
                project_id: 2,
                project_owner_id: 1,
                teammate_id: [1]
            },
            3: {
                project_id: 3,
                project_owner_id: 2,
                teammate_id: [2,4,5]
            }
        }
    },
    ui: {
        loading: true / false
    },
    errors: {
        login: ["Incorrect username and / or password"],
        projectForm: ["Project body cannot be blank"],
        taskForm: ["Task body cannot be blank"],
  },
    session: { currentUserId: 25 }
}