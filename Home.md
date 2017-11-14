##Welcome to the React-UI-TEST wiki!

The goal of this test is to demonstrate core principles and understanding of React and related tools.  Attention to detail, code quality, function and component composability will all be taken in account.  There's no single correct way to complete this test.

### Project

Please complete one or more react components that fulfill the following requirements:

1) Visit https://twentyoverten.com/register and toggle the option to Yes, revealing a custom select box.

2) Create one or more react components that replicate the functionality and design of this select box.

3) Please complete this and send a result as a zip file to luiscampos555@outlook.com
   You can ask any questions along the way if you need help on anything or clarification through the email.

#### Requirements

* The following events should be available: `onSelect`, `onFocus`, `onBlur` and passed as props.

* Styling should be done using [styled-components](https://www.styled-components.com/) and utilize theme provider styles.

* The component should accept an `Array` of objects in the following format:

```
 [{
   label: 'Select One',
   value: 'select_one'
 }] 
```

* The select box should be able to be provided a value as a selected value.

* A default `label` and `value` should be able to be provided.  If not provided, the first option in the array should be the default.

Bonus (not required): Write snapshot tests to ensure valid rendering.

Below is the existing SaSS code used for this select box which can be utilized/used for reference.

```

// Custom Select Dropdown
.select-wrapper {
  margin: 24px 0 34px;

  &.flush-top {
    margin-top: 0;
  }

  &.inline {
    margin: 0;
    line-height: 0;
  }
}

.select-flush {
  .select-wrapper {
    margin-top: 0;
  }
}


.select-control {
  display: inline-block;
  vertical-align: middle;
  position: relative;
  // margin: 0 0 20px;
  // margin: 24px 0 34px;
  text-align: left;
  z-index: 2;
  width: 100%;
  font-size: 18px;
  line-height: 24px;
  color: rgba($gray, .4);

  -webkit-touch-callout: none;
  -webkit-user-select: none;
  -khtml-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none;

  select {
    display: none;
  }

  &:before {
    content: '';
    position: absolute;
    width: 100%;
    height: 100%;
    top: 50%;
    left: 0;
    background: $offWhite;
    border: 2px solid $lightGray;
    // background: darken($darkGray, 4%);
    // border: 2px solid $gray;
    border-radius: 2px;
    backface-visibility: hidden;
    transform: translateY(-50%);
    transition: height 0.4s;
  }

  &:after {
    content: '';
    display: block;
    position: fixed;
    top: 0;
    left: 0;
    width: 0;
    height: 0;
    background: $offWhite;
    // background: $black;
    opacity: 0;
    z-index: -1;
    backface-visibility: hidden;
    transition: opacity .3s linear, width 0s .3s, height 0s .3s;
  }

  > span.selected {
    display: block;
    position: relative;
    cursor: pointer;
    padding: 8px 34px 8px 10px;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    border: 2px solid $lightGray;
    // border: 2px solid $gray;
    border-radius: 2px;
    transition: opacity 0.3s .3s, border .2s, color .2s;

    &:after {
      display: block;
      position: absolute;
      top: 0;
      right: 0;
      margin: 10px 5px;
      font-size: 20px;
      content: "\e5d7";
      font-family: 'tot-icons' !important;
      speak: none;
      font-style: normal;
      font-weight: normal;
      font-variant: normal;
      text-transform: none;
      line-height: 1;

      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
    }
  }

  &.filled {
    &:before {
      border-color: $gray;
      // border-color: $green;
    }

    > span.selected {
      border-color: $gray;
      color: $darkGray;
      // border-color: $green;
      // color: $white;
      font-weight: 300;
    }
  }

  &.disabled {
    pointer-events: none;

    > span.selected {
      border-color: $lightGray;
      color: rgba($gray, .8);
    }
  }

  .dropdown {
    position: absolute;
    top: 50%;
    left: 50%;
    width: 100%;
    height: 141px;
    padding: 0 2px;
    visibility: hidden;
    overflow: hidden;
    -webkit-overflow-scrolling: touch;
    border-radius: 2px;
    transform: translate3d(-50%,-50%,0);
    z-index: 9;
  }

  .scroller {
    padding: 0 !important;

    .ps-scrollbar-y-rail {
      margin: 2px 0 !important;
    }
  }

  ul.dropdown-options {
    list-style: none;
    margin: 0;
    padding: 0;
    width: 100%;
    overflow: hidden;

    li {
      position: relative;
      transform: translateX(50px);
      opacity: 0;
      transition: opacity 0.3s, transform .3s ease;

      span {
        display: block;
        position: relative;
        cursor: pointer;
        padding: 8px 34px 8px 10px;
        white-space: nowrap;
        overflow: hidden;
        text-overflow: ellipsis;
        transition: all .1s linear;
        color: $gray;
        // color: $lightGray;

        &.default {
          color: rgba($gray, .8);

          &:hover {
            color: lighten(rgba($gray, .8), 10%);
          }
        }

        &:hover {
          background: $lightGray;
          color: $darkGray;
          // background: $darkGray;
          // color: $white;

          strong.font {
            box-shadow: -4px 0 10px 10px $lightGray;
          }
        }

        strong.font {
          display: block;
          position: absolute;
          padding: 2px 6px 1px;
          top: 50%;
          transform: translateY(-50%);
          right: 10px;
          border-radius: 4px;
          background: $gray;
          font-family: $proxima;
          font-size: 9px;
          line-height: 1.5;
          font-weight: 600;
          color: $white;
          box-shadow: -4px 0 10px 10px $offWhite;
          letter-spacing: .5px;
          text-transform: uppercase;
          transition: all .1s linear;
        }
      }
    }
  }

  &.open {
    z-index: 3;

    &:before {
      border-color: $gray;
      height: 145px;
    }

    &:after {
      width: 100%;
      height: 100%;
      opacity: .6;
      transition: opacity .3s linear, width 0s 0s, height 0s 0s;
    }

    > span.selected {
      opacity: 0;
      transition-delay: 0s;
    }

    .dropdown {
      overflow-y: auto;
      visibility: visible;
    }

    ul.dropdown-options {
      li {
        transform: translateX(0);
        opacity: 1;

        &:first-child {
          transition-delay: 0.2s;
        }

        &:nth-child(2) {
          transition-delay: 0.3s;
        }

        &:nth-child(3) {
          transition-delay: 0.4s;
        }

        &:nth-child(4) {
          transition-delay: 0.5s;
        }

        &:nth-child(5) {
          transition-delay: 0.6s;
        }

        &:nth-child(6) {
          transition-delay: 0.7s;
        }

        &:nth-child(7) {
          transition-delay: 0.8s;
        }

        &:nth-child(8) {
          transition-delay: 0.9s;
        }

        &:nth-child(9) {
          transition-delay: 1s;
        }
      }
    }
  }

  &.short {
    .dropdown {
      height: 80px;
    }

    &.open {
      &:before {
        height: 84px;
      }
    }
  }

  // DARK THEME
  .night & {
    color: rgba($gray, .8);

    &:before {
      background: darken($darkGray, 4%);
      border: 2px solid $gray;
    }

    &:after {
      background: $darkGray;
    }

    > span.selected {
      border: 2px solid $gray;
    }

    &.filled {
      &:before {
        border-color: $green;
      }

      > span.selected {
        border-color: $green;
        color: $white;
      }
    }

    ul.dropdown-options {
      li {
        span {
          color: $lightGray;

          strong.font {
            box-shadow: -4px 0 10px 10px darken($darkGray, 4%);
          }

          &:hover {
            background: $darkGray;
            color: $white;

            strong.font {
              box-shadow: -4px 0 10px 10px $darkGray;
            }
          }
        }
      }
    }

    &.open {
      &:before {
        border-color: $green;
      }
    }
  }

  &.select-sm {
    font-size: 11px;
    line-height: 18px;

    > span.selected {
      padding: 0 18px 0 10px;
      font-weight: 400;

      &::after {
        margin: 2px;
        font-size: 13px;
      }
    }

    ul.dropdown-options {
      li {
        span {
          padding: 8px 16px 8px 10px;
        }
      }
    }
  }
}
```