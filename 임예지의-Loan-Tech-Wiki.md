## **1. 장바구니 페이지**
- **각 상품의 상세페이지에서 장바구니에 상품을 담을 수 있도록 했습니다.**
<img src="https://github.com/1myeji/mini-project-fe/assets/106291546/843744f8-5c01-4183-ad2a-73f68ff35be1" width="18%" height="18%"/>
    
- **RTK-Query를 사용하여 API 통신을 했습니다.**
    
    ```jsx
    import { createApi } from "@reduxjs/toolkit/query/react";
    import { base } from "./apiSlice";
    
    export const cartApi = createApi({
      reducerPath: "cartApi",
      baseQuery: base,
      tagTypes: ["Cart"], // 캐싱에 사용될 태그의 타입
      endpoints: builder => ({
        getCart: builder.query<IData, String>({
          query: () => "/baskets",
          providesTags: ["Cart"], // 받아온 데이터에 태그 부여
        }),
        addCart: builder.mutation({
          query: (cartData: IProductId) => {
            return {
              url: "/baskets",
              method: "POST",
              body: cartData,
            };
          },
          invalidatesTags: ["Cart"],
        }),
        deleteCart: builder.mutation({
          query: productId => ({
            url: `/baskets/${productId}`,
            method: "DELETE",
          }),
          invalidatesTags: ["Cart"],
        }),
      }),
    });
    
    export const { useGetCartQuery, useAddCartMutation, useDeleteCartMutation } =
      cartApi;
    ```
    
    ```jsx
    const { data: cart, isLoading, isFetching } = useGetCartQuery("");
    const [items, setItems] = useState([]); // 장바구니 아이템 배열
    
    useEffect(() => {
      if (cart?.data) {
        setItems([...cart.data]);
      }
    }, [cart]);
    ```
    
    - items에 장바구니 아이템 배열을 다시 넣어준 이유는 밑에 전체선택 관련한 로직을 짜야했기 때문입니다.
    - 장바구니 아이템 추가, 삭제
        
        ```jsx
        const [deleteCart] = useDeleteCartMutation();
        const [addOrderList] = useAddOrderListMutation();
        ```
        

- **전체선택 input(checkbox)**    
 <img src="https://github.com/1myeji/mini-project-fe/assets/106291546/160ce48c-a9eb-45d0-99a7-9f213e6869e9" width="18%" height="18%"/>  
 
```jsx
// 전체선택 checkbox
<input
  type='checkbox'
  id='select-all'
  checked={selectAll}
  onChange={handleSelectAllCheckboxChange}
/>

const [selectAll, setSelectAll] = useState(false); // 전체 선택 체크박스 상태

// 전체 선택 체크박스의 상태 변경 이벤트 핸들러
const handleSelectAllCheckboxChange = () => {
  const updatedItems = items.map(item => {
    return {
      ...item,
      isChecked: !selectAll,
    };
  });
  setItems(updatedItems);
  setSelectAll(!selectAll);
};
```
```jsx
// 장바구니 item 객체
interface DaumData {
  productId: string;
  brand: string;
  logo: string;
  name: string;
  price: number;
  detail: string;
  rate: number;
  recommend: boolean;
}
```
- 장바구니 item 객체에 isChecked 속성을 만들어줬습니다. (선택된 체크박스 구분하기 위해)
- checked={selectAll}
    - checked=”true” or “false” (selectAll state로 관리)
- onChange={handleSelectAllCheckboxChange}
    - 전체 선택 체크박스의 상태가 변경될 때마다 각 장바구니 아이템의 isChecked 속성을 !selectAll로 변경해줬습니다.

    
- **각 장바구니 아이템의 체크박스 상태 변경**
    
    ```jsx
    {items?.map((value: DaumData) => (
      <CartElement
        cartData={value}
        deleteCart={deleteCart}
        addOrderList={addOrderList}
        key={value.productId}
        allOrderModal={allOrderModal}
        setAllOrderModal={setAllOrderModal}
        handleItemCheckboxChange={handleItemCheckboxChange}
        orderList={orderList}
      />
    ))}
    
    // 각 아이템 체크박스 (CartElement.tsx)
    <input
      type="checkbox"
      checked={cartData.isChecked}
      onChange={() => handleItemCheckboxChange(cartData.productId)}
    />
    
    // 각 아이템 체크박스의 상태 변경 이벤트 핸들러
    const handleItemCheckboxChange = (productId: string) => {
      const updatedItems = items.map(item => {
        if (item?.productId === productId) {
          return {
            ...item,
            isChecked: !item.isChecked,
          };
        }
        return item;
      });
      setItems(updatedItems);
      setSelectAll(updatedItems.every(item => item.isChecked));
    };
    ```
    
    - onChange={( ) ⇒handleItemCheckboxChange(cartData.productId)}
        - map 메소드를 사용해 items 배열에 요소 중, productId가 같은 걸 찾아내 isCheked 속성을 변경해주어 items 배열을 업데이트 시켜주었습니다.
    - setSelectAll(updatedItems.every(item => item.isChecked));
        - 전체 선택 체크박스 상태도 신경써줘야 했습니다.
        - 만약 updatedItems의 모든 요소에 대해 isChecked 속성이 참이면 true, 그렇지 않으면 false를 반환하도록 했습니다.
    
- **장바구니에 담긴 상품 신청하기**
    
    ```jsx
    let orderList = []; // 신청상품 리스트
    const [allOrderModal, setAllOrderModal] = useState(false); 
    
    // 신청상품 리스트 만들기
    useEffect(() => {
    	items?.map(value => {
    		if (value.isChecked) {
    		  return orderList.push(value.productId);
    		}
    	});
    }, [allOrderModal]);
    
    <button
      className={`block text-center text-3xl ${
        isValid ? `bg-yellow cursor-pointer` : `bg-gray cursor-not-allowed`
      } text-white py-6 rounded-t-3xl bottom-0 absolute w-full left-0`}
      onClick={() => {
        setAllOrderModal(true);
      }}
    >
      신청하기
    </button>
    ```
    
    - 신청하기 버튼을 클릭하면, allOrderModal의 상태가 변경되고, isChecked 속성이 true인 장바구니 아이템들의 productId만 orderList배열에 넣어주었습니다. (상품 신청할 때, 필요한 정보가 productId만 있으면 되기 때문에)
    - 신청하기 버튼 활성화
    
    ```jsx
    const [isValid, setIsValid] = useState(false); // 신청하기 버튼 활성화 상태
    
    // 신청하기 버튼 활성화 여부
    useEffect(() => {
      const find = items.find(value => {
        return value.isChecked === true;
      });
      if (find) setIsValid(true);
      else setIsValid(false);
    }, [items]);
    ```
    
    - 장바구니 item들 중에 isChecked 속성이 true인 요소가 있다면 isValid를 true로 바꿔주고, true인 요소가 없다면 isValid를 false로 바꿔줬습니다.

- **모든 페이지에서 상품이 없을 경우**
<img src="https://github.com/1myeji/mini-project-fe/assets/106291546/a3424674-27ab-4e01-9fe9-21524f52e3c6" width="18%" height="18%"/>

  - 빈화면을 구성하여 사용자에게 다음 행동에 대한 힌트와 함께 정보를 제공해주었습니다.
    
- **로딩중일 때, Skeleton UI**
  - 더 나은 사용자 경험을 위해 Skeleton 컴포넌트를 만들었습니다.
<img src="https://github.com/1myeji/mini-project-fe/assets/106291546/5f9e56e6-66b2-4508-893b-ad0697a790d1" width="18%" height="18%"/>

```jsx
{isLoading || isFetching ? (
    <SkeletonWishListElement />
  ) : (
    items?.length === 0 && (
      <EmptyCart>
        <MdOutlineShoppingCart className="text-7xl" />
        <p className="text-center font-extrabold text-lg">
          장바구니에
          <br />
          담긴 상품이 없습니다.
        </p>
      </EmptyCart>
    )
  )}
```
## 2. 위시리스트 페이지
**장바구니 페이지와 동작방식, 디자인이 비슷합니다.**

<img src="https://github.com/1myeji/mini-project-fe/assets/106291546/446595ea-21bd-478b-aa7e-296c3b3f0d17" width="20%" height="20%"/>

```jsx
// (page/user/WishList.tsx)
// RTK Query 사용
const { data: wishlist, isLoading, isFetching } = useGetWishListQuery("");
const [deleteWishList] = useDeleteWishListMutation();
const [addCart] = useAddCartMutation();

// 각 위시리스트 아이템
{wishlist?.data?.map((value: DaumData) => (
  <WishListElement
    wishlistData={value}
    addCart={addCart}
    deleteWishList={deleteWishList}
    key={value.productId}
  />
))}
```
<br/>
<br/>

**장바구니 담기 버튼 클릭**

```jsx
// (WishListElement.tsx)
const { data: cart } = useGetCartQuery(''); // 장바구니 list
const [addModal, setAddModal] = useState(false);

<button
  onClick={(event) => {
    event.stopPropagation();
    setAddModal(true);
  }}
> 담기 </button>

{addModal && (
  <ConfirmModal
    title='장바구니에 담으시겠습니까?'
    description=''
    onConfirm={async () => {
      const find = cart?.data.find(
        (value) => value.productId === wishlistData.productId,
      );
      if (find) {
        setAddModal(false);
        setAlertModal(true);
        return;
      }
      await addCart({ productId: wishlistData.productId });
      await deleteWishList(wishlistData.productId);
      setAddModal(false);
    }}
    onCancel={() => setAddModal(false)}
  />
)}

{alertModal && (
  <AlertModal
    setAlertModal={setAlertModal}
    content='이미 존재하는 상품입니다.'
  />
)}
```

- 위시리스트에서 장바구니로 상품을 이동시키고 싶을 때, find 메소드를 사용하여 이미 장바구니에 담긴 상품이라면, AlertModal을 띄워 주었습니다.
- 장바구니에 담기지 않은 상품이면 addCart를 통해 장바구니에 넣어주고, 위시리스트에서 제거해주었습니다.
<br/>
<br/>

**각 상품의 상세페이지에서 하트아이콘을 눌러 위시리스트에 추가**

<img src="https://github.com/1myeji/mini-project-fe/assets/106291546/fc65032b-b365-4af2-9af4-ad1d14dc1892" width="20%" height="20%"/>

```jsx
// 상품상세페이지 - 하트아이콘
<div
  onClick={() => {
    setLike(!like);
  }}
>
  {like ? (
    <AiFillHeart className='text-orange' />
  ) : (
    <AiOutlineHeart className='text-gray' />
  )}
</div>
```

```jsx
const [detail, setDetail] = useState<IProduct>(); // detail은 상세페이지 상품의 정보를 담고 있음
const [like, setLike] = useState(false);

useEffect(() => {
  if (like) {
    addWishList({
      productId: detail?.productId,
    });
  } else {
    deleteWishList(detail?.productId);
  }
}, [like]);
```

- like state를 사용하여 위시리스트 추가, 삭제 기능을 구현했습니다.

## 3. 신청 내역 페이지

**신청 내역을 보여주는 페이지입니다. 신청관련 API에서도 RTK-Query를 사용하여 코드를 작성했습니다.**

<img src="https://github.com/1myeji/mini-project-fe/assets/106291546/c4380459-7872-4a19-98e7-598143f44573" width="20%" height="20%"/>

- 신청 내역 페이지에서 신청 취소 할 수 있도록 했습니다.

**금융 상품 신청하기**

<img src="https://github.com/1myeji/mini-project-fe/assets/106291546/26f65a75-9009-45e4-883b-c509968b0112" width="20%" height="20%"/>
<img src="https://github.com/1myeji/mini-project-fe/assets/106291546/80b10f31-49a4-411c-a235-74f9f66bc699" width="20%" height="20%"/>
<br/>
<br/>

```jsx
{allOrderModal && (
  <ConfirmModal
    title="신청하시겠습니까?"
    description=""
    onConfirm={async () => {
      const res = await addOrderList({
        products_id_list: [...orderList],
      });
      if (!res.data) {
        setAllOrderModal(false);
        setOverAmount(true);
      } else {
        orderList.map(async (value: number) => {
          await deleteCart(value);
        });
        setAllOrderModal(false);
        navigate("/user/orderlist");
      }
    }}
    onCancel={() => setAllOrderModal(false)}
  />
)}

{overAmount && (
  <AlertModal
    setAlertModal={setOverAmount}
    content="대출 가능 금액을 초과하였습니다."
  />
)}
```

- 신청하기 버튼 클릭 시, orderList안에 있는 상품들을 신청해주고, 장바구니에서 제거해주었습니다.
- 대출 가능 금액이 초과한 경우, AlertModal을 띄워주었습니다.
