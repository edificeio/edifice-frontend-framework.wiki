# Check user's rights

Inside each new application made with `edifice-react-boilerplate`, you have access to a basic `rights` store with `zustand`

```
import { RightRole } from "edifice-ts-client";
import { create } from 'zustand';

type UserRights = Record<RightRole, boolean>;

interface UserRightsState {
  userRights: UserRights;
  setUserRights: (rights: UserRights) => void;
}

/**
 * Basic store for managing "rights"
 * Use this store with `checkUserRight` utils from @edifice-ui/react
 * You can check rights in a react-router loader
 * And set userRights within the store to get a stable global state
 */
export const useUserRightsStore = create<UserRightsState>((set) => ({
  userRights: {
    creator: false,
    contrib: false,
    manager: false,
    read: false,
  },
  setUserRights: (rights: UserRights) => set({ userRights: rights }),
}));
```

Best way to check rights is inside a react-router's loader:
- First, you need to fetch a resource to have access to `rights` array
- Then, you can pass this data to the `checkUserRight` utility
- Finally, send `userRights` to the store

```
export const loader = (queryClient: QueryClient) => async ({params, request}): LoaderFunctionArgs) => {
  
  // Fetch resource rights
  const app = await queryClient.ensureQueryData(queryOptions(params.id));

  const userRights = await checkUserRight(app.rights);
  const { setUserRights } = useUserRightsStore.getState();
  setUserRights(userRights);
}
```

Then you can use the store in any component or re-export via a custom hook to add other methods that manipulate rights.

1. Direct access
```
const userRights = useUserRightsStore((state) => state.userRights);
```

2. Through a custom hook
```
export const useAccessStore = () => {
  const { user } = useUser();

  const userRights = useUserRightsStore((state) => state.userRights);

  const hasRightToDoSomething = () => {
    const right = userRights.creator ||
      userRights.manager
    return right;
  };

  const hasRightToDoSomethingElse = (item: value) => {
    const right = (userRights.creator ||
      userRights.manager ||
      (userRights.contrib &&
        item?.owner?.userId.includes(user?.userId as string))) as boolean;

    return right;
  };

  return { userRights, hasRightToDoSomething, hasRightToDoSomethingElse };
};
```